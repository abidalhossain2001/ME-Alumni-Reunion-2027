# IUBAT Mechanical Alumni Reunion 2027 — Profile Picture Maker

A static, mobile-friendly website based on the supplied reunion frame.

## Run locally
Open `index.html` in a modern browser. For best compatibility, you can also run a local static server from this folder:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Publish free with GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html` and the `assets` folder (keep the folder structure).
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site and open the URL it provides.

The photo is processed locally in the visitor's browser; no photo upload server is required.
