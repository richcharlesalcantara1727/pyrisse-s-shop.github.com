# Pyrisse's shop 🕯️

A one-page interactive shop: header, about, projects (products), ordering and contact.
Built with plain HTML, CSS and JavaScript.

## Files
| File | Purpose |
|------|---------|
| `index.html` | Page structure (semantic tags) |
| `style.css` | Styling, dark mode, responsive media queries |
| `app.js` | Greeting, dark-mode button, cart, ordering, `fetch("/hello")` |
| `server.js`, `package.json` | **Bonus:** Express server with a `/hello` route |

## Publish on GitHub Pages
1. Create a repository on GitHub named **`yourusername.github.io`** (replace with your real username). Set it to Public.
2. Upload every file in this folder (drag and drop on the repo page, or use git):
   ```bash
   git init
   git add .
   git commit -m "Add Pyrisse's shop"
   git branch -M main
   git remote add origin https://github.com/yourusername/yourusername.github.io.git
   git push -u origin main
   ```
3. On GitHub open **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Wait 1–2 minutes and open **https://yourusername.github.io** (HTTPS is on automatically; tick *Enforce HTTPS* if shown).
5. Submit that link.

> Common errors: `index.html`, `style.css` and `app.js` must sit in the same folder (the root), spelled exactly the same, and GitHub Pages must be enabled in Settings.

## Run the bonus server locally
```bash
npm install
npm start
```
Open http://localhost:3000 and press **Call /hello** in the Contact section.
(On GitHub Pages there is no server, so the button shows a friendly message instead.)
