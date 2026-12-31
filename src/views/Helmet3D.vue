<template>
  <main class="helmet-page">
    <header class="helmet-page-header">
      <h1>3D Darth Vader Helmet Test</h1>
      <p>Move your cursor around the screen to test tracking behaviour.</p>

      <div class="helmet-controls" role="group" aria-label="3D helmet controls">
        <button
          type="button"
          :class="{ active: mode === 'look' }"
          @click="mode = 'look'"
        >
          Look at Cursor
        </button>

        <button
          type="button"
          :class="{ active: mode === 'follow' }"
          @click="mode = 'follow'"
        >
          Follow Cursor
        </button>

        <button type="button" @click="rotateFacing">
          Rotate Front ({{ facingOffsetDeg }}°)
        </button>
      </div>
    </header>

    <section class="helmet-canvas-wrap">
      <VaderHelmet3D :mode="mode" :facing-offset-deg="facingOffsetDeg" />
    </section>
  </main>
</template>

<script setup>
import { ref, onMounted } from "vue";
import VaderHelmet3D from "@/components/helmet/VaderHelmet3D.vue";

const mode = ref("look");
const facingOffsetDeg = ref(0);

function rotateFacing() {
  facingOffsetDeg.value = (facingOffsetDeg.value + 90) % 360;
}

onMounted(() => {
  document.title = "3D Helmet Test — Joe O'Regan SWAPI App";
});
</script>

<style scoped>
.helmet-page {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: calc(100vh - 80px);
  padding: 1rem;
  box-sizing: border-box;
}

.helmet-page-header {
  text-align: center;
  margin-bottom: 0.75rem;
}

.helmet-page-header h1 {
  margin: 0 0 0.25rem;
  font-size: 1.6rem;
}

.helmet-page-header p {
  margin: 0 0 0.9rem;
  opacity: 0.85;
}

.helmet-controls {
  display: inline-flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  justify-content: center;
}

.helmet-controls button {
  padding: 0.45rem 0.9rem;
  border-radius: 6px;
  border: 1px solid #800000;
  background: transparent;
  color: inherit;
  cursor: pointer;
  font-size: 0.9rem;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.helmet-controls button:hover,
.helmet-controls button.active {
  background: #800000;
  color: #ffffff;
}

.helmet-canvas-wrap {
  width: 100%;
  max-width: 960px;
  height: 65vh;
  min-height: 460px;
}
</style>
