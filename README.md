# STFE – AR Product Viewer

A browser-based 3D CAD model viewer using Google's `<model-viewer>` component.

## Files

Keep these files together in the repository root:

- `index.html` – viewer page
- `model.glb` – 3D model for web and Android AR
- `model.usdz` – model for iPhone/iPad Quick Look AR

## Run locally

Open the repository with a local web server (rather than relying on `file://`), for example with VS Code Live Server.

## Publish with GitHub Pages

1. Open the repository **Settings**.
2. Select **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. Wait for GitHub Pages to publish the site.

The website URL will normally be:

`https://sarthakmitkari.github.io/model/`

## Use AR

- **Android:** Open the published page in a supported browser. AR availability depends on device/browser support and Google Play Services for AR.
- **iPhone/iPad:** Open the page in Safari on a compatible device. The `model.usdz` file is used by Quick Look.

## Updating the CAD model

Replace `model.glb` and `model.usdz` with the new exports, keeping the exact filenames and repository paths. If you change the filenames, update `src` and `ios-src` in `index.html`.

## Notes

- The page uses relative model paths, so it works from the GitHub Pages project URL.
- Serve the page over HTTPS for AR features.
- Make sure both model files are valid exports and that the GLB/USDZ versions represent the same product.
