# CAR GAME: Dead Man Tell No Tale

> The web page for a Unity WebGL car game.

This repository holds the browser page and loading-screen files for the game. The Unity `Build` folder with the game data is not included, so the page cannot start the game by itself.

## Files

- `index.html` - page that loads the Unity WebGL player
- `TemplateData/` - Unity loading-screen styles and images

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/CAR-GAME.git
cd CAR-GAME
```

1. Export the game from Unity for **WebGL** and copy its `Build` folder next to `index.html`. The file names must match those in `index.html`.
2. Serve the folder locally, because browsers block WebGL builds opened as plain files:
   ```bash
   python -m http.server 8000
   ```
3. Open `http://localhost:8000`.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
