# World Speaker

A sleek, interactive web application that lets you explore the world's languages through a beautiful map interface. Select a country, choose from its primary languages, and instantly translate your phrases using Google Translate.

## 🌍 Features

- **Interactive World Map**: A seamless, high-performance map using Leaflet and TopoJSON.
- **Triple-Layer Interactivity**: Advanced map implementation ensuring the world remains fully interactive across all repetitions (seamless horizontal wrapping).
- **100% Global Coverage**: Dedicated language mappings for all 254 countries, territories, and specialized polygons present in the TopoJSON dataset.
- **Smart Translation Links**:
  - **Platform-Aware**: Automatically detects your device to provide the most reliable experience (deep-linking to the Google Translate app on mobile, and the full web interface on desktop).
  - **Pre-filled Context**: Automatically carries your selected phrase and target language into the translation interface.
- **Modern UI/UX**:
  - **Dynamic Theme**: A premium dark-themed interface with vibrant accents.
  - **Responsive Design**: Optimized for both mobile and desktop exploration.
  - **Auto-Fill Convenience**: Start translating immediately with pre-populated example phrases.

## 🛠️ Technology Stack

- **Frontend**: Vanilla HTML5, CSS3, and JavaScript (ES6+).
- **Mapping**: [Leaflet.js](https://leafletjs.com/) for interactive maps.
- **Data Visualization**: [D3.js](https://d3js.org/) and [TopoJSON](https://github.com/topojson/topojson) for precise geographical rendering.
- **Translation Services**: Powered by Google Translate.

## 🚀 Getting Started

Simply open `index.html` in any modern web browser. No complex setup or installation required!

1.  Enter a phrase you want to translate.
2.  Click on any country on the map.
3.  Select the desired language from the list.
4.  Click the language button to see the translation.

## 📖 Project Structure

- `index.html`: The main application structure, styling, and map logic.
- `languages.js`: A comprehensive database mapping countries to their primary/official languages and Google Translate codes.

---
Created with ❤️ by Antigravity
