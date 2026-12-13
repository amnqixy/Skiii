# SNOWLINE: WILD DESCENT

A mobile-first 3D alpine skiing game for GitHub Pages.

## GitHub Pages deployment

1. Create a public GitHub repository.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Open the Pages URL shown by GitHub after deployment.

## Mobile notes

- Works in modern mobile browsers with WebGL support.
- On iPhone, open the GitHub Pages URL in Safari.
- Use the on-screen steering buttons or drag the screen. Tilt controls require sensor permission.
- Vibration is browser/device dependent.
- Three.js is loaded from jsDelivr, with unpkg as a fallback. Internet access is required.
- Touch devices start with conservative graphics settings to reduce GPU load.

## Troubleshooting

If the 3D engine cannot start, the game now displays the exact initialization stage and browser error instead of a generic message. Use **오류 내용 복사** and share that diagnostic text when asking for help.

For a new version, replace the existing `index.html` in the repository root and commit the change. GitHub Pages will redeploy automatically.
