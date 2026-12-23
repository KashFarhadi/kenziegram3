# Kenziegram 3

## Run it

Needs Node.js 18 or later (tested with Node 24).

```sh
npm ci
node app.js
```

Then open http://localhost:3000. Uploads are saved in `public/uploads`. Run it from the repository root. It relies on a case-insensitive file system (the macOS default): the code looks for `views`, but the folder is named `Views`.
