# Invitation Maker

A static page that adds a personalised name page in front of `invitation.pdf`, then lets you preview and download the result.

There is no build step and nothing to install. Everything the page needs is in this folder:

- `index.html`: the page
- `invitation.pdf`: the invitation that goes after the name page (replace this file to change it)
- `assets/pdf-lib.min.js`: PDF library (pdf-lib 1.17.1)
- `assets/ganesha.jpg`: the Ganesh ji photo on the name page
- `assets/fonts/`: Kalam (handwriting), Tiro Devanagari Hindi and Cormorant Garamond

## Run locally
```
python3 -m http.server
```
Open http://localhost:8000. If you open `index.html` directly from the file system, the browser blocks the PDF and photo.

## Deploy to Vercel
- **CLI:** run `npx vercel` in this folder, then `npx vercel --prod`.
- **Dashboard:** import the Git repo and set **Root Directory** to `invitation-maker`. Set Framework Preset to **Other**, and leave the build command and output directory empty.
