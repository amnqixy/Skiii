# SNOWLINE — WILD DESCENT

A single-file, mobile-first 3D skiing game designed for GitHub Pages.

## Publish with GitHub Pages

1. Create a new GitHub repository (for example, `snowline-wild-descent`).
2. Upload `index.html` to the repository root. You may also upload this `README.md`.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)`, then click **Save**.
6. Wait for GitHub Pages to publish the site. Open the displayed `https://<username>.github.io/<repository>/` address.

## Controls

- Touch: drag left/right across the game view.
- On-screen buttons: hold the left/right arrows.
- Keyboard: `A` / `D` or left/right arrow keys.
- Motion: on the title screen, tap **기울기 조작 활성화** and grant motion permission. Hold the phone upright, then tilt left/right.
- Pause: tap `Ⅱ` or press Space.

## Notes

- The game is a static site: no server, build step, npm install, or GitHub Actions workflow is required.
- Three.js is loaded from jsDelivr using an import map, so the published page needs an internet connection to load the 3D engine.
- GitHub Pages serves over HTTPS, which is important for iPhone motion-sensor permission prompts.
- iOS Safari may not expose vibration support. The game calls the vibration API when available; touch controls remain available regardless.
- Use **Settings → Graphics quality** to trade visual quality for frame rate on older phones.
- All terrain, trees, obstacles, skier geometry, sky, and snowfall are generated in code. No extra image or model files are needed.
