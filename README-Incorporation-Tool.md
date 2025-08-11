# CH/EV Data Incorporation Tool — Deploy (GitHub Pages)

This folder contains a single static page `index.html`. No build step required.

## Quick Deploy (Web UI)
1. Go to GitHub → create a new repository (e.g., `incorporation-tool`).
2. Click **Add file → Upload files**.
3. Drag **index.html** (and optionally this README) into the upload area → **Commit**.
4. Open **Settings → Pages**.
   - **Source**: Deploy from a branch
   - **Branch**: `main` (or `master`) and **/** (root)
   - Click **Save**
5. Wait ~30–90 seconds. Your site will be at:  
   `https://<USERNAME>.github.io/<REPO>/`

## Update Later
- Replace `index.html` in the repo and commit. Pages redeploys automatically.
- If you don't see changes, hard-refresh or add `?v=2` to the URL.

## Optional
- Custom domain: set it in **Settings → Pages**, then add a CNAME at your DNS provider.
- If the **Save** button is greyed out on Pages: make sure you committed `index.html` first, then choose **Branch** and **Folder**.