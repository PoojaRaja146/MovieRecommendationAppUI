# Movie Recommendation App: Svelte Frontend

Single-page frontend for the movie recommendation app. It lets users **list, search, add, update and delete
movies, actors, directors, genres and users**, and browse movies by actor, director or genre.

It talks to the Spring Boot REST API in
[MovieRecommendationAppBackend](https://github.com/PoojaRaja146/MovieRecommendationAppBackend).
Built as a university project.

## Tech stack

- **Svelte 3** with **Rollup**
- **svelte-routing / svelte-spa-router** for client-side routing
- **Axios** and the Fetch API for calls to the REST backend
- **GitHub Actions** CI that installs dependencies and builds the app on every push to `main`

## Features

- Admin pages for **movies, actors, directors, genres and users**
- For each entity: **list, search, add, update and delete** screens
- Browse **movies by actor, director or genre**, using the backend's relationship endpoints
- Separate home pages for admin and user views

## Running locally

**Prerequisites:** Node.js 20, and the [backend](https://github.com/PoojaRaja146/MovieRecommendationAppBackend)
running on `http://localhost:8086`

```bash
cd my-svelte-project
npm install
npm run dev
```

Then open the address shown in the terminal (by default <http://localhost:8080>).

To build for production:

```bash
npm run build
npm start
```

## Project structure

```
my-svelte-project/src/
├── App.svelte
├── main.js
└── routes/
    ├── Home/       # Home, admin page, user page, login page
    ├── Admin/      # Admin overview per entity
    ├── Movie/      # add / update / delete / list / search movies
    ├── Actor/      # ... the same for actors
    ├── Director/
    ├── Genre/
    └── User/
```

## Notes and possible improvements

- The backend recommends similar movies (`GET /movies/{id}/recommendations`); showing these recommendations
  on each movie's page is the next planned frontend feature.

- The login page is a simple placeholder, not real authentication. A next step would be securing the app
  with OAuth2 / OpenID Connect (for example, Keycloak).
- The backend URL is currently written into the components; moving it into one configuration value would
  make deployment easier.
- Migrate from the Rollup template to Vite / SvelteKit.
