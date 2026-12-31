# Vue.js SWAPI (The Star Wars API) Project
## joe-oregan-front-end-dev-app

![Vue 3.5](https://img.shields.io/badge/Vue-3.5.30-35495e?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D)
![Composition API](https://img.shields.io/badge/Vue_3-Composition_API-41b883?style=for-the-badge&logo=vue.js&logoColor=white)
![Router 5](https://img.shields.io/badge/Router-5.0.4-42b883?style=for-the-badge&logo=vue.js&logoColor=white)
![Express 5](https://img.shields.io/badge/Express-5.2.1-000000?style=for-the-badge&logo=express&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-1.13.6-5a29e4?style=for-the-badge&logo=axios&logoColor=white)
![Three.js 0.188](https://img.shields.io/badge/Three.js-0.188.0-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![NPM Version](https://img.shields.io/badge/NPM-%3E%3D10.0.0-cb3837?style=for-the-badge&logo=npm)

![Status](https://img.shields.io/website?url=https%3A%2F%2Fvuejs-frontenddemo.onrender.com&logo=render&style=flat-square&label=LIVE) 
![Version](https://img.shields.io/badge/version-0.1.0-007ec6?style=flat-square)
![Dark Mode](https://img.shields.io/badge/Dark%20Mode-Enabled-black?style=flat-square&logo=darkreader&logoColor=white)
![UI/UX](https://img.shields.io/badge/UI%2FUX-Optimized-FF69B4?style=flat-square&logo=adobe-lightroom)
![Performance](https://img.shields.io/badge/Performance-Optimized-orange?style=flat-square&logo=googlechrome&logoColor=white)
![Maintained](https://img.shields.io/badge/Maintained%3F-yes-green.svg?style=flat-square)
![Vulnerabilities](https://img.shields.io/badge/vulnerabilities-0-brightgreen?style=flat-square)

![SWAPI Explorer](https://img.shields.io/badge/SWAPI_EXPLORER-Star_Wars_Database-FFE81F?style=for-the-badge&labelColor=000000)
![Force](https://img.shields.io/badge/May_The_Force-Be_With_You-red?style=for-the-badge&logo=starwars&logoColor=black)

![GitHub repo size](https://img.shields.io/github/repo-size/joeaoregan/vue-swapi-api-app?style=flat-square&color=orange)
![Last Commit](https://img.shields.io/github/last-commit/joeaoregan/vue-swapi-api-app?style=flat-square&color=blue)
![Stars](https://img.shields.io/github/stars/joeaoregan/vue-swapi-api-app?style=social)

---

[Vue.js](https://vuejs.org/) project using [SWAPI ~~swapi.dev~~ ~~swapi.tech~~ swapi.dev](https://swapi.dev/)
- Depends which one is working whenever I add updates
- SWAPI, The Star Wars API

## Links

- [Live Render App](https://vuejs-frontenddemo.onrender.com/ "See App on Render")
- [YouTube Demo](https://youtu.be/IHqwXBT4aNg)
- [Portfolio Docs](https://joeaoregan.github.io/projects/#star-wars-api-swapi-application)

## Installation & Running

To run the project locally:

```
npm install
npm run serve
```

## Features

- Fetches all [People](https://swapi.dev/api/people/) and [Planet](https://swapi.dev/api/planets/) from SWAPI
- Sortable table columns
- Live search filter
- Clickable homeworld button opens planet popup
- Formatted timestamps (created / edited)
- Star Wars–themed loading screen
- Component‑scoped CSS
- Clean project structure
- Client‑side pagination (page navigation + adjustable page size)
- Dark mode toggle
- Interactive 3D Darth Vader helmet demo (`/#/3d`) built with Three.js and cursor tracking

## Screenshots

![Three.js 3D](docs/images/helmet-3d-cursor.webp "Helmet 3D Cursor")

###### Added a GLB file to follow the cursor movement around the screen /3d

![Vue.js App 1](screenshots/screenshot1.png "Vue.js App 1")

###### Vue.js App 1

![Vue.js App 2](docs/images/tatooine-popup.webp "Vue.js App 2 - Popup")

###### Vue.js App 2 - Planet Information Popup

![Vue.js App 3](docs/images/search-not-found.webp "Vue.js App 3 - User Error")

###### Vue.js App 3 - User Not Found Error

![Vue.js App 4](docs/images/svg/loading-screen.svg "Vue.js App 4 - Loading Screen")

###### Vue.js App 4 - Star Wars-themed loading screen

### Customise configuration

See [Configuration Reference](https://cli.vuejs.org/config/).

## Tech Stack

- Vue 3 (Composition API + Options API hybrid)
- Vue Router 5 (hash-based routing)
- Three.js (WebGL / `.glb` 3D rendering)
- Axios for API requests
- Express 5 (static production server)
- Component‑scoped CSS
- Hosted on Render

## Project Structure

```
public/
  glb/          # 3D GLB models (darth_vader_helmet.glb)
src/
  assets/       # Images, icons, logos
  components/
    darkmode/   # Dark mode toggle
    helmet/     # 3D Darth Vader helmet (Three.js)
    loading/    # Loading screen
    navbar/     # Navigation bar
    pagination/ # Pagination component
    popup/      # Planet + Person popups
    scroll/     # Scroll-to-top button
    scrolling/  # Star Wars intro text
    search/     # SearchBox component
    table/      # PeopleTable & PlanetsTable components
  router/       # Vue Router setup
  styles/       # Main style
  views/
    About.vue     # Scrolling intro page
    Helmet3D.vue  # Interactive 3D helmet demo (/3d)
    Home.vue      # Main SWAPI table view
    NotFound.vue  # 404 page
  App.vue       # Root component
  main.js       # App entry point
```

---

## Recent Changes

- Added interactive `/3d` Darth Vader helmet demo using Three.js (`.glb` model with cursor tracking)
- Switched back to swapi.dev
- Cleaned up Home.vue and UserTable.vue
- Added Star Wars–themed loading screen
- Moved component styles into dedicated CSS files
- Improved date formatting
- Fixed sorting and filtering logic
- Improved project structure

#### SWAPI.tech

([Swapi.tech](https://swapi.tech)) API data for comparison:
[People](https://swapi.tech/api/people/?page=1&format=json) and [Planet](https://swapi.tech/api/planets/1/?page=1&format=json) JSON data

---

## 3D Model Attribution

> [!NOTE]  
> The Darth Vader Helmet `.glb` model used on the `/#/3d` demo page was downloaded from [Sketchfab — Darth Vader Helmet](https://sketchfab.com/3d-models/darth-vader-helmet-6d4da7fbe3864661a1305c2feac01d8f#download).

---

*This project is not affiliated with or endorsed by Lucasfilm Ltd.\
Star Wars and all related properties are trademarks of Lucasfilm Ltd.*

---

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/joeaoregan)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/joeaoregan/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:joeaoregan@yahoo.ie)

&copy; 2026 Joe O'Regan

[⬆️ Back to Top](https://github.com/joeaoregan/vue-swapi-api-app)

</div>