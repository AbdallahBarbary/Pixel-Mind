# PixelMind Lab

PixelMind Lab is a cinematic, single-page AI image generator frontend inspired by space-travel landing pages and liquid-glass creative tools. It uses a mocked image pipeline by default, so the full app works without a backend or API key.

## What It Includes

- Text-to-image UI with prompt input, style selector, loading shimmer, and generated image display
- Mock generation using `https://picsum.photos/512/512?random={n}` after a 3 second delay
- Daily quota in `localStorage`, capped at 3 generations per 24 hours
- Gallery history in `localStorage` with prompt, style, timestamp, and image URL
- Click-to-expand gallery modal
- Download and copy-link controls
- First-session cinematic intro using `sessionStorage`
- Full-bleed video backgrounds with JavaScript-driven crossfade loops
- No backend, build tools, or framework required

## Run Locally

Open `index.html` directly in your browser.

Because all CSS and JavaScript are embedded in the file, it also works on GitHub Pages as-is.

## Switch From Mock Mode To Hugging Face

Open `index.html` and find the config object near the top of the script:

```js
const CONFIG = {
  apiKey: "",           // paste Hugging Face API key here when ready
  mockMode: true,       // true = use placeholder images, false = call real API
  dailyLimit: 3,
  model: "stabilityai/stable-diffusion-xl-base-1.0"
};
```

To connect the real API:

1. Paste your Hugging Face token into `apiKey`.
2. Change `mockMode` to `false`.
3. In the `requestImage()` function, use the clearly labeled `TODO: replace with real API call` block as the fetch implementation guide.

The selected style is already appended to the prompt through `STYLE_KEYWORDS`, so Realistic, Anime, and Sketch modes will carry through to the real model.

## Deploy To GitHub Pages

1. Create a GitHub repository.
2. Upload `index.html` and `README.md`.
3. Go to **Settings > Pages**.
4. Set the source to your main branch.
5. Open the published Pages URL after GitHub finishes deployment.

## Reset Local Demo Data

The app stores quota and gallery data locally in your browser. To reset it, open DevTools Console and run:

```js
localStorage.removeItem("pixelmind.quota.v1");
localStorage.removeItem("pixelmind.gallery.v1");
sessionStorage.removeItem("pixelmind.introPlayed");
location.reload();
```
