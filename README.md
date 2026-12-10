# terms.html / privacy.html

Two static pages for the TikTok developer app form (Terms of Service URL, Privacy Policy URL).
No external assets, no JS, no tracking; open them directly or host them anywhere static.

- `terms.html` -> paste as **Terms of Service URL**
- `privacy.html` -> paste as **Privacy Policy URL**
- `index.html` -> optional landing page linking both (useful if you also need a homepage)

Publish options, easiest first:

## GitHub Pages

```powershell
cd C:\proyek-tumbuhan\legal
git init
git add .
git commit -m "legal pages"
# create an empty public repo on github.com, then:
git remote add origin https://github.com/<user>/<repo>.git
git branch -M main
git push -u origin main
```

Then: repo -> Settings -> Pages -> Source "Deploy from a branch", branch `main`, folder `/ (root)` -> Save.
URLs after ~1 minute:

```
https://<user>.github.io/<repo>/terms.html
https://<user>.github.io/<repo>/privacy.html
```

## Netlify drop

1. `https://app.netlify.com/drop`
2. Drag the `legal` folder in.
3. Copy the generated `https://<name>.netlify.app/terms.html` and `/privacy.html`.

## Notion

Create two pages, paste the text, `Share` -> `Publish to web`, use those URLs.

Before submitting: open both URLs in a private window (no login) and confirm they load.
Replace `<email>` if it is not the developer account address.
