# Movies Wireframe - Primary Development Environment 🎨

**The go-to place for feature development!**

A single-file vanilla JavaScript implementation of the Movies application that uses LocalStorage for data persistence. This is where all new features should be prototyped before being ported to production frameworks.

## Why Develop Here First?

✅ **Instant Feedback** - No build step, just save and refresh
✅ **Pure Focus** - No framework complexity, just HTML/CSS/JS
✅ **Rapid Iteration** - Test UX/UI ideas in seconds
✅ **Easy Sharing** - Send a single HTML file for demos
✅ **No Dependencies** - Works anywhere, anytime
✅ **Featuring** - The beloved "Bark to the Future" 🐕 and friends!

## Features

- **Zero Dependencies**: Pure HTML, CSS, and JavaScript
- **Offline First**: All data stored in browser LocalStorage
- **No API Required**: Works completely offline
- **Complete Functionality**: All three views (Browse, Top 100, Recommendations)
- **Fun Sample Data**: 10 adorable animal-themed movies

## Sample Movies

1. 🛍️ Fluffy Goes Shopping
2. 🐱 The Adventures of Captain Whiskers
3. 🐕 Bark to the Future
4. 🐧 Penguin in the City
5. 🐹 The Great Hamster Escape
6. 🦉 Owl in the Office
7. 🦝 Raccoon's Restaurant
8. 🐻 The Dancing Bear
9. 🐘 Elephant Goes to School
10. 🦊 Fox and the Freelancer

## Architecture

### Single File
- **index.html**: Contains all HTML, CSS, and JavaScript in one file
- No build process required
- No node_modules or dependencies

### State Management
```javascript
const state = {
  currentView: 'browse',
  searchQuery: '',
  ratingMovieId: null,
  highlightedMovieId: null,
  isGenerating: false
}
```

### LocalStorage Schema
```javascript
movies_wireframe_movies         // Array of all movies
movies_wireframe_watchlist      // Array of watchlist items
movies_wireframe_watched        // Array of watched movies with ratings/rankings
movies_wireframe_recommendations // Array of generated recommendations
```

### Router
- Hash-based routing (#browse, #top100, #recommendations)
- No library needed

### Rendering
- Template literals for HTML generation
- Manual DOM updates (no virtual DOM)
- Event delegation for interactions

## Running Locally

### Option 1: Open Directly
```bash
open /Users/chris/dev-movies/movies-wireframe/index.html
```

### Option 2: Docker
```bash
cd /Users/chris/dev-movies/movies-wireframe
docker build -t movies-wireframe .
docker run -d -p 4206:80 movies-wireframe
```

Then visit: http://localhost:4206

### Option 3: Python HTTP Server
```bash
cd /Users/chris/dev-movies/movies-wireframe
python3 -m http.server 4206
```

## Functionality

### Browse View
- View all 10 movies in a grid
- Search by title or genre
- Add movies to watchlist
- Rate movies (6-10 scale)
- Visual movie posters (emoji icons)

### Top 100 View
- List view of all rated movies
- Drag-to-reorder with up/down arrows
- Highlight animation on reorder
- Smooth scrolling to keep movie in view
- Personal ratings and IMDB ratings displayed

### Recommendations View
- Generate recommendations based on watched movies
- Match scores (5-10 scale)
- Recommendation reasons
- Dismiss unwanted recommendations
- Add recommended movies to watchlist or mark as watched

## Interactions

All the same interactions as the Vue/React/Angular versions:
- ➕ Add to Watchlist
- ✓ Seen (triggers rating)
- ★ Rate (6-10 stars)
- ▲▼ Move Up/Down (in Top 100 view)
- 🔄 Generate Recommendations
- ✕ Dismiss Recommendation

## Data Persistence

All data persists in browser LocalStorage:
- Survives page refresh
- Unique to your browser
- Can be cleared via browser DevTools
- Reset by clearing LocalStorage

## Development

Open browser DevTools to see console logs:
```
[Wireframe] App initializing...
[Wireframe] Initializing storage...
[Wireframe] Initializing router...
[Wireframe] Initial render...
[API] getMovies
[BrowseView] Rendering
[Wireframe] App ready!
```

## Comparison to Framework Versions

| Feature | Wireframe | Vue/React/Angular |
|---------|-----------|-------------------|
| **File Size** | ~31KB | ~100KB+ (minified) |
| **Dependencies** | 0 | 10+ npm packages |
| **Build Time** | None | 1-2 seconds |
| **Load Time** | Instant | ~500ms |
| **Data Source** | LocalStorage | REST API |
| **Reactivity** | Manual | Automatic |
| **Learning Curve** | Low | Medium-High |

## Development Workflow

**This is your starting point for all new features!**

1. **Prototype Here First**
   - Open `index.html` in your browser
   - Modify the HTML/CSS/JS directly
   - Test interactions and UX flows
   - Share with stakeholders for feedback

2. **Once Proven, Port to Vue**
   - Copy the proven patterns to `movies-vue`
   - Connect to real API
   - Add proper error handling
   - Deploy to production

3. **Benefits of This Approach**
   - 🚀 Faster iteration cycles
   - 💡 Focus on UX before implementation details
   - 👥 Easier stakeholder demos (no setup needed)
   - 🐛 Catch UX issues early
   - 📝 Living documentation of features

## Use Cases

Perfect for:
- 🎨 **Feature Prototyping** - New UI patterns and interactions
- 📚 **Learning** - Understanding SPA patterns without framework overhead
- 🧪 **UX Testing** - Get feedback without backend dependency
- 📱 **Offline Demos** - Show features anywhere, anytime
- 🚀 **Quick MVPs** - Prove concepts rapidly

## Limitations

- No TypeScript
- No hot module replacement
- Manual DOM updates
- Single file (could be split)
- LocalStorage size limits (~5-10MB)

## Future Enhancements

Potential additions:
- Import/Export data as JSON
- More animal movies!
- Dark mode toggle
- Movie posters from external API
- Share recommendations via URL

## License

Personal project - Sample data for demonstration purposes only.
