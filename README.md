# AI Recipe Finder

A modern web application that helps you discover recipes by searching online or identifying dishes from photos.

![AI Recipe Finder](https://img.shields.io/badge/Status-Active-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Features

### Recipe Search
- **Local Search**: Search through a curated database of recipes by dish name or ingredients
- **Online Search**: Scrape real recipes from AllRecipes.com (toggle option)
- **Smart Filtering**: Find recipes by what ingredients you have on hand

### AI Dish Recognition
- **Photo Upload**: Upload a photo of any dish
- **Camera Capture**: Take a photo directly from your device
- **AI Identification**: Get recipe suggestions based on the dish in your photo

### Recipe Details
- Complete ingredient lists
- Step-by-step cooking instructions
- Nutritional information (calories, protein, carbs, fat)
- Cooking time and serving sizes

### Favorites
- Save your favorite recipes
- Persistent storage (survives browser refresh)
- Works with both local and online recipes

## Demo

Simply open `index.html` in your browser to start using the app!

## Usage

### Local Search
1. Click "Search Recipes"
2. Enter a dish name (e.g., "pasta", "chicken")
3. Click Search

### Online Search (Web Scraping)
1. Click "Search Recipes"
2. Toggle ON "Search online (scrapes AllRecipes.com)"
3. Enter a dish name
4. Click Search

### Photo Recognition
1. Click "Snap a Dish"
2. Upload a photo or take one with your camera
3. Click "Identify This Dish"

## Technical Details

- **Frontend**: Pure HTML, CSS, and JavaScript (no frameworks)
- **Web Scraping**: Uses CORS proxies to fetch recipes from AllRecipes.com
- **Storage**: LocalStorage for favorites persistence
- **Responsive**: Works on desktop and mobile devices

## Project Structure

```
ai-recipe-finder-project/
├── index.html      # Main application file (all-in-one)
├── README.md       # This file
└── LICENSE         # MIT License
```

## Limitations

- **Web Scraping**: May occasionally fail due to CORS proxy limitations
- **AI Recognition**: Currently uses simulated AI (demo mode)
- **Online Recipes**: Depends on AllRecipes.com HTML structure

## Future Enhancements

- [ ] Integrate real AI API (GPT-4 Vision) for dish recognition
- [ ] Add more recipe sources
- [ ] User accounts for cross-device sync
- [ ] Meal planning feature
- [ ] Shopping list generator

## License

MIT License - feel free to use and modify!

## Author

Created with Claude AI assistance.
