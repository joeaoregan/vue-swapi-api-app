<template>
  <div class="helmet-3d-stage" ref="containerRef">
    <div v-if="loading && showStatus" class="helmet-3d-status">
      Loading 3D helmet...
    </div>
    <div v-else-if="error && showStatus" class="helmet-3d-status helmet-3d-error">
      {{ error }}
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch } from "vue";
import * as THREE from "three";
import { GLTFLoader } from "three/examples/jsm/loaders/GLTFLoader.js";
import { RoomEnvironment } from "three/examples/jsm/environments/RoomEnvironment.js";

const props = defineProps({
  modelUrl: {
    type: String,
    default: () => `${process.env.BASE_URL}glb/darth_vader_helmet.glb`,
  },
  mode: {
    type: String,
    default: "look", // "look" | "follow"
  },
  facingOffsetDeg: {
    type: Number,
    default: 0,
  },
  cameraZ: {
    type: Number,
    default: null,
  },
  fitPadding: {
    type: Number,
    default: 1.25,
  },
  showStatus: {
    type: Boolean,
    default: true,
  },
  trackRelativeToElement: {
    type: Boolean,
    default: false,
  },
});

const containerRef = ref(null);
const loading = ref(true);
const error = ref("");

let renderer = null;
let scene = null;
let camera = null;
let pmremGenerator = null;
let envRenderTarget = null;
let pivotGroup = null;
let modelGroup = null;
let boundingRadius = 1.4;
let animationFrameId = null;
let resizeObserver = null;

// Normalised pointer coordinates in [-1, 1]
const pointer = { x: 0, y: 0 };
const smoothPointer = { x: 0, y: 0 };

const prefersReducedMotion =
  typeof window !== "undefined" &&
  window.matchMedia("(prefers-reduced-motion: reduce)").matches;

function updatePointerFromClient(clientX, clientY) {
  let nx;
  let ny;

  if (props.trackRelativeToElement && containerRef.value) {
    const rect = containerRef.value.getBoundingClientRect();
    const centreX = rect.left + rect.width / 2;
    const centreY = rect.top + rect.height / 2;
    nx = (clientX - centreX) / (window.innerWidth * 0.5);
    ny = -(clientY - centreY) / (window.innerHeight * 0.5);
  } else {
    nx = (clientX / window.innerWidth) * 2 - 1;
    ny = -(clientY / window.innerHeight) * 2 + 1;
  }

  pointer.x = Math.max(-1, Math.min(1, nx));
  pointer.y = Math.max(-1, Math.min(1, ny));
}

function handlePointerMove(event) {
  updatePointerFromClient(event.clientX, event.clientY);
}

function handleTouch(event) {
  if (event.touches && event.touches.length > 0) {
    const touch = event.touches[0];
    updatePointerFromClient(touch.clientX, touch.clientY);
  }
}

function handlePointerLeave() {
  pointer.x = 0;
  pointer.y = 0;
}

function updateCameraDistance() {
  if (!camera) return;
  if (props.cameraZ !== null) {
    camera.position.z = props.cameraZ;
    return;
  }

  // Fit the full 3D bounding sphere into both vertical and horizontal FOV
  // so the helmet never clips against the canvas edges at any rotation angle
  const vFov = THREE.MathUtils.degToRad(camera.fov);
  const hFov = 2 * Math.atan(Math.tan(vFov / 2) * camera.aspect);
  const minFov = Math.min(vFov, hFov);
  camera.position.z = (boundingRadius / Math.sin(minFov / 2)) * props.fitPadding;
}

function updateSize() {
  if (!containerRef.value || !renderer || !camera) return;
  const width = containerRef.value.clientWidth || 100;
  const height = containerRef.value.clientHeight || 100;
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
  updateCameraDistance();
  renderer.setSize(width, height, false);
}

watch(
  () => props.facingOffsetDeg,
  (deg) => {
    if (modelGroup) {
      modelGroup.rotation.y = THREE.MathUtils.degToRad(deg);
    }
  }
);

watch(
  () => [props.cameraZ, props.fitPadding],
  () => {
    updateCameraDistance();
  }
);

onMounted(() => {
  const container = containerRef.value;
  if (!container) return;

  scene = new THREE.Scene();

  const width = container.clientWidth || 100;
  const height = container.clientHeight || 100;

  camera = new THREE.PerspectiveCamera(38, width / height, 0.1, 100);
  updateCameraDistance();

  renderer = new THREE.WebGLRenderer({
    antialias: true,
    alpha: true,
    powerPreference: "high-performance",
  });
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
  renderer.setSize(width, height, false);
  renderer.outputColorSpace = THREE.SRGBColorSpace;
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.25;
  container.appendChild(renderer.domElement);

  // Studio environment reflections so glossy black clearcoat surfaces catch highlights
  pmremGenerator = new THREE.PMREMGenerator(renderer);
  envRenderTarget = pmremGenerator.fromScene(new RoomEnvironment(), 0.04);
  scene.environment = envRenderTarget.texture;

  // Key, fill, and subtle rim lighting
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
  scene.add(ambientLight);

  const keyLight = new THREE.DirectionalLight(0xffffff, 1.8);
  keyLight.position.set(3, 5, 6);
  scene.add(keyLight);

  const rimLight = new THREE.DirectionalLight(0x88ccff, 1.2);
  rimLight.position.set(-4, 2, -4);
  scene.add(rimLight);

  const fillLight = new THREE.DirectionalLight(0xff4444, 0.45);
  fillLight.position.set(4, -2, -2);
  scene.add(fillLight);

  // Pivot group handles cursor rotation/translation; modelGroup handles base facing offset
  pivotGroup = new THREE.Group();
  modelGroup = new THREE.Group();
  modelGroup.rotation.y = THREE.MathUtils.degToRad(props.facingOffsetDeg);
  pivotGroup.add(modelGroup);
  scene.add(pivotGroup);

  const loader = new GLTFLoader();
  loader.load(
    props.modelUrl,
    (gltf) => {
      const root = gltf.scene;

      // Auto-centre and normalise scale so the helmet fits cleanly at the origin
      const box = new THREE.Box3().setFromObject(root);
      const size = new THREE.Vector3();
      const centre = new THREE.Vector3();
      box.getSize(size);
      box.getCenter(centre);

      const maxDim = Math.max(size.x, size.y, size.z) || 1;
      const targetScale = 2.2 / maxDim;

      root.position.sub(centre);
      root.scale.setScalar(targetScale);
      root.position.multiplyScalar(targetScale);

      modelGroup.add(root);

      // Measure normalised bounding sphere so camera distance fits all rotation angles
      const normBox = new THREE.Box3().setFromObject(modelGroup);
      const normSphere = normBox.getBoundingSphere(new THREE.Sphere());
      boundingRadius = normSphere.radius || 1.4;
      updateCameraDistance();

      loading.value = false;
    },
    undefined,
    (err) => {
      console.error("Failed to load GLB model:", err);
      error.value = "Could not load 3D helmet model.";
      loading.value = false;
    }
  );

  // Pointer events for desktop/stylus + passive touch events for smooth mobile drag tracking
  window.addEventListener("pointermove", handlePointerMove, { passive: true });
  window.addEventListener("pointerdown", handlePointerMove, { passive: true });
  window.addEventListener("touchstart", handleTouch, { passive: true });
  window.addEventListener("touchmove", handleTouch, { passive: true });
  window.addEventListener("pointerleave", handlePointerLeave, { passive: true });
  window.addEventListener("resize", updateSize);

  if (typeof ResizeObserver !== "undefined") {
    resizeObserver = new ResizeObserver(updateSize);
    resizeObserver.observe(container);
  }

  const animate = () => {
    animationFrameId = requestAnimationFrame(animate);

    const damping = prefersReducedMotion ? 0.03 : 0.1;
    smoothPointer.x += (pointer.x - smoothPointer.x) * damping;
    smoothPointer.y += (pointer.y - smoothPointer.y) * damping;

    if (pivotGroup) {
      const maxYaw = prefersReducedMotion ? 0.25 : 0.65;
      const maxPitch = prefersReducedMotion ? 0.18 : 0.45;

      pivotGroup.rotation.y = smoothPointer.x * maxYaw;
      pivotGroup.rotation.x = -smoothPointer.y * maxPitch;

      if (props.mode === "follow") {
        const vFov = THREE.MathUtils.degToRad(camera.fov);
        const visibleHeight = 2 * Math.tan(vFov / 2) * camera.position.z;
        const visibleWidth = visibleHeight * camera.aspect;

        const targetX = smoothPointer.x * (visibleWidth * 0.34);
        const targetY = smoothPointer.y * (visibleHeight * 0.28);

        pivotGroup.position.x += (targetX - pivotGroup.position.x) * damping;
        pivotGroup.position.y += (targetY - pivotGroup.position.y) * damping;
      } else {
        pivotGroup.position.x += (0 - pivotGroup.position.x) * damping;
        pivotGroup.position.y += (0 - pivotGroup.position.y) * damping;
      }
    }

    renderer.render(scene, camera);
  };

  animate();
});

onUnmounted(() => {
  if (animationFrameId) cancelAnimationFrame(animationFrameId);

  window.removeEventListener("pointermove", handlePointerMove);
  window.removeEventListener("pointerdown", handlePointerMove);
  window.removeEventListener("touchstart", handleTouch);
  window.removeEventListener("touchmove", handleTouch);
  window.removeEventListener("pointerleave", handlePointerLeave);
  window.removeEventListener("resize", updateSize);

  if (resizeObserver) {
    resizeObserver.disconnect();
    resizeObserver = null;
  }

  if (scene) {
    scene.traverse((obj) => {
      if (obj.isMesh) {
        if (obj.geometry) obj.geometry.dispose();
        const materials = Array.isArray(obj.material)
          ? obj.material
          : [obj.material];
        materials.forEach((mat) => {
          if (!mat) return;
          Object.values(mat).forEach((val) => {
            if (val && typeof val.dispose === "function") val.dispose();
          });
          mat.dispose();
        });
      }
    });
  }

  if (envRenderTarget) envRenderTarget.dispose();
  if (pmremGenerator) pmremGenerator.dispose();

  if (renderer) {
    renderer.dispose();
    if (renderer.domElement && renderer.domElement.parentNode) {
      renderer.domElement.parentNode.removeChild(renderer.domElement);
    }
  }
});
</script>

<style scoped src="./style.css"></style>
