# Carnet Website - 部署版

This package contains the deployed static one-page website for Carnet.

## Version

- Version name: 部署版
- Production URL: https://carnet.earth
- Netlify site: carnet-earth
- Netlify default URL: https://carnet-earth.netlify.app
- Deployment package path: `outputs/carnet-site-package`

## Files

- `index.html` - main website file.
- `assets/carnet-logo-from-board.png` - temporary Carnet logo asset extracted from the supplied brand-board screenshot.

## Notes

- This is a static HTML/CSS/JS prototype. It does not require a build step or local server.
- The demo request form validates required fields, then opens a pre-filled email to `hello@carnet.earth` using `mailto:`.
- The current logo asset was extracted from a low-resolution screenshot. Replace it with the final SVG or high-resolution transparent PNG when available.
- The page is responsive and includes desktop/mobile styling.
