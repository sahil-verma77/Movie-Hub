# 🎬 MovieHub

A responsive movie discovery website where you can search for movies and TV shows, explore posters, and view detailed information about your selected title. MovieHub uses the **OMDb API** to fetch movie data and ratings.

🌐 **[Live Demo](https://sahil-verma77.github.io/Movie-Hub/)**

## ✨ Features

- 🔎 Search for movies and TV shows by title.
- 🖼️ Browse movie posters, titles, and release years.
- 📄 View detailed information, including plot, genre, runtime, release date, IMDb rating, director, writer, cast, language, and country.
- ⭐ Open the selected title's IMDb page directly.
- 📱 Responsive layout with a mobile navigation menu.
- ⚡ Loading indicators, error messages, and fallback images.
- 🎞️ A selection of titles is displayed when the website first loads.

## 🛠️ Tech Stack

- HTML5
- Tailwind CSS
- CSS3
- JavaScript (Vanilla JS)
- [OMDb API](https://www.omdbapi.com/)

## 🚀 Getting Started

This is a static website, so no package installation or build step is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/sahil-verma77/Movie-Hub.git
   ```

2. Open the project folder:

   ```bash
   cd Movie-Hub
   ```

3. Open `index.html` in your browser, or use the **Live Server** extension in Visual Studio Code.

## 🔑 API Key

MovieHub uses an OMDb API key in its JavaScript files. To use your own key, update the `apikey` value in both `script.js` and `movie-details.js`.

## 📁 Project Structure

```text
Movie-Hub/
├── index.html          # Movie search page
├── movie-details.html  # Movie details page
├── script.js           # Search and movie listing logic
├── movie-details.js    # Movie details fetching and display
└── style.css           # Custom styles
```

---

Made with 🎬 and JavaScript.
