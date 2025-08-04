# React + Vite + appwrite + tailwindcss

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

<div align="center">
  <h3 align="center">A Movie Application</h3>
</div>

## 🔋 Features

- 🎬 **Browse All Movies**: Discover a diverse collection of movies available on the platform.  
- 🔍 **Search Functionality**: Quickly find any movie by title using the built-in search feature.  
- 📈 **Trending Movies**: Dynamic algorithm highlights the most popular and trending titles.  
- 🧑‍🎨 **Modern UI/UX**: Clean and intuitive interface built for an enjoyable user experience.  
- 📱 **Fully Responsive**: Optimized for seamless use across desktop, tablet, and mobile devices.  
- ♻️ **Reusable Code Architecture**: Designed with modular, scalable components for maintainability.

---

## 🤸 Quick Start

Follow the steps below to get this project running locally.

### ✅ Prerequisites

Make sure the following tools are installed on your machine:

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/en/)
- [npm](https://www.npmjs.com/)

### 📦 Clone the Repository

```bash
git clone https://github.com/fernandoq2020/react_movies.git
cd react_movies

### 📥 Install Dependencies

```bash
npm install
```

### ⚙️ Environment Variables

Create a `.env.local` file in the project root and add your API keys:

```env
VITE_TMDB_API_KEY=

VITE_APPWRITE_PROJECT_ID=
VITE_APPWRITE_DATABASE_ID=
VITE_APPWRITE_COLLECTION_ID=
```

> Replace the placeholder values with your credentials from [The Movie Database](https://developer.themoviedb.org/reference/intro/getting-started) and [Appwrite](https://apwr.dev/JSM050).

### 🚀 Run the Project

Start the development server:

```bash
npm run dev
```

Your app should now be running at `http://localhost:5173` (or as specified in the terminal).
