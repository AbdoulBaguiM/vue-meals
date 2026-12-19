# Vue Meals

A Vue 3 meal discovery application that uses [TheMealDB](https://www.themealdb.com/) to browse random meals and search recipes by name, first letter, or ingredient.

## Features

- View 10 random meals on the home page
- Search meals by name
- Browse meals alphabetically
- Browse ingredients and filter meals by ingredient
- View meal details, including ingredients, measurements, instructions, and source links
- Open recipes on YouTube from meal cards and detail pages
- Responsive layout styled with Tailwind CSS

## Tech Stack

- [Vue 3](https://vuejs.org/)
- [Vue Router](https://router.vuejs.org/)
- [Vuex](https://vuex.vuejs.org/)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Axios](https://axios-http.com/)
- [TheMealDB API](https://www.themealdb.com/api.php)

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/AbdoulBaguiM/vue-meals.git
   cd vue-meals
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a local environment file:

   ```bash
   cp .env.example .env
   ```

   The example configuration points the app to TheMealDB:

   ```dotenv
   VITE_API_BASE_URL=https://www.themealdb.com/api/json/v1/1/
   ```

### Run Locally

```bash
npm run dev
```

The development server runs at `http://localhost:3000`.

### Production Build

```bash
npm run build
npm run preview
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server on port 3000 |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |

## Application Routes

| Route | Purpose |
| --- | --- |
| `/` | Random meal suggestions |
| `/by-name/:name?` | Search meals by name |
| `/by-letter/:letter?` | Browse meals by first letter |
| `/ingredients` | Search available ingredients |
| `/by-ingredient/:ingredient` | Meals using a selected ingredient |
| `/meal/:id` | Full meal details |

## Project Structure

```text
src/
├── components/       # Reusable layout, navigation, and meal cards
├── router/           # Vue Router configuration
├── store/            # Vuex state, actions, mutations, and getters
├── views/            # Route-level pages
├── axiosClient.js    # Shared Axios client
├── App.vue           # Application root
└── main.js           # Vue application entry point
```
