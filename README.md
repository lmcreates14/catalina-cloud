# Catalina Cloud

A simple file cloud: upload, download, search and delete files. Everything is one file (`index.html`), no build step.

## Put it online with GitHub Pages

1. Create a new repository on github.com (for example `catalina-cloud`).
2. Click **Add file → Upload files**, drop in `index.html` and `README.md`, then **Commit changes**.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose branch **main** and folder **/ (root)**, then **Save**.
5. After a minute your site is live at `https://YOUR-USERNAME.github.io/catalina-cloud/`.

## How saving works

Files are saved in your browser's IndexedDB, so they stay after you refresh or close the tab.

- Files live only in the browser and device where you uploaded them.
- Clearing site data or browsing history removes them.
- Private/incognito windows do not keep them.
- Browsers allow a lot of space, but not unlimited. Very large files may fail to save.

GitHub Pages only hosts static pages and has no server, so storing files that every device can see needs an online backend (for example Supabase Storage or Firebase Storage).
