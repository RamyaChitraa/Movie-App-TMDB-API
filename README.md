🎬 Movie App

A React-based Movie Application that lets users explore popular movies, search for specific titles, and manage their watchlist using The Movie Database (TMDB) API.

🌟 Features

🔍 Search Movies: Instantly find movies by title.

🎞️ Popular Movies: Browse trending and popular films from TMDB.

🧭 Pagination: Easily navigate between multiple pages of movie results.

❤️ Watchlist: Add and view your favorite movies in a personalized list.

🖼️ High-quality Posters: Movie posters fetched dynamically from TMDB.

🌈 Responsive Design: Fully responsive layout built with Tailwind CSS.

🧩 Tech Stack

⚛️ React.js

🎨 Tailwind CSS

🌐 TMDB API

💾 Local Storage (for Watchlist)

🚀 Installation & Setup
# 1. Clone the repository
git clone https://github.com/RamyaChitraa/Movie-App.git

# 2. Navigate to project folder
cd Movie-App

# 3. Install dependencies
npm install

# 4. Run the app
npm run dev


Then open http://localhost:5173/
 (or as shown in terminal).

🔑 API Setup

Go to TMDB Developer
 and create a free account.

Generate an API Key (v3 auth).


🌍 Deployment
To deploy on GitHub Pages:

bash
Copy code
npm run deploy
Then visit 👉 https://ramyachitraa.github.io/Movie-App


Replace it in your code inside Home.jsx:

const API_KEY = "your_api_key_here";
