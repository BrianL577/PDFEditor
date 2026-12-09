# PDF Touch-up — handoff for Claude Code

## Executive summary

PDF Touch-up is a small editor that runs entirely in the browser. It makes light edits to a PDF without breaking the layout. The user can:

- erase an area,
- erase an embedded image,
- replace existing text in a matching font,
- add new text,

and then save the edited PDF.

The whole app is the single file `index.html` next to this document. It has no build step, no backend and no dependencies to install. **Your job is to ship that file as it is**: put it in a GitHub repo and deploy it on Vercel as a static site. Do not rewrite it, port it to a framework or "clean it up". Change it only where this document asks.

The PDF never leaves the browser. Nothing is uploaded.

## Tasks

1. Create the repo layout:
   ```
   pdf-touchup/
   ├── index.html      ← the provided file, unchanged
   ├── HANDOFF.md      ← this file (optional; or rename to README.md)
   └── vercel.json     ← optional, see below
   ```
2. `git init`, commit, and push to a new GitHub repo named `pdf-touchup`. Use `gh repo create pdf-touchup --public --source=. --push`, or `--private` if the user prefers.
3. Deploy to Vercel with either option:
   - **Dashboard:** go to vercel.com → Add New → Project → import the repo. Set Framework Preset to **Other**, leave the build command empty, and set the output directory to `.` (the root). Then deploy.
   - **CLI:** run `npm i -g vercel`, then `vercel` (link the project, accepting the defaults), then `vercel --prod`.
4. Optional `vercel.json` to add basic security headers:
   ```json
   {
     "headers": [
       { "source": "/(.*)", "headers": [
         { "key": "X-Content-Type-Options", "value": "nosniff" },
         { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" }
       ]}
     ]
   }
   ```
   Do **not** add a Content-Security-Policy unless it allows `cdnjs.cloudflare.com` (scripts, plus the pdf.js worker through `blob:` and `worker-src`), `fonts.googleapis.com` and `fonts.gstatic.com`, and `blob:` and `data:` for images. A CSP that is too strict breaks the app without any error on the page.
5. Run the acceptance checks below against the deployed URL, then give the user the link.

## How saving works (required behaviour)

Clicking **Save edited PDF** must always save the **edited** PDF: the original bytes with every edit drawn on top. It must never save the untouched original.

1. **Chrome, Edge and Opera (desktop):** the button first calls `window.showSaveFilePicker()`. That opens the system Save As dialog, where the user picks a folder and a file name. The default name is `<original name> (edited).pdf`. Only after that does the app build the PDF and write it with `createWritable()`. The dialog is opened *before* the slow build so the browser still treats the click as a user gesture. Keep that order. Cancelling the dialog shows "Save cancelled." and saves nothing.
2. **Firefox, Safari and mobile** (no `showSaveFilePicker`): the app builds the PDF and starts a normal download through a blob URL and `<a download>`. The file goes to the user's Downloads folder, or the browser asks where to save it if the user has turned on that browser setting.

This is already implemented in `index.html` (search for `$('#save').onclick`). The Save As dialog only works on HTTPS or localhost, and Vercel serves HTTPS.

## Architecture (for maintenance)

**Libraries,** loaded from cdnjs with pinned versions. Keep the versions as they are:
- pdf.js 3.11.174 (UMD, global `pdfjsLib`). Renders the pages and finds the positions of images and text.
- pdf-lib 1.17.1 (UMD, global `PDFLib`). Writes the output PDF.

**Core idea:** the app never rebuilds or re-flows the document. Every edit is stored as an object in viewport coordinates at scale 1. On save, pdf-lib loads the *original* bytes and draws the edits on top:

| Edit kind | What it stores | What it draws on save |
|---|---|---|
| `erase` | `x, y, w, h, fill` (hex), `fillMode` (`auto`/`#ffffff`/`custom`), optional `src` (the text run it replaced) | A filled rectangle |
| `text` | `x, y` (top-left), `text` (may contain `\n`), `size` (pt), `font` (`Helvetica`/`Times`/`Courier`), `bold`, `italic`, `color` | One `drawText` per line, using a pdf-lib standard font |

**Key functions:**
- `openBytes(bytes, name)` loads the document with pdf.js. It always passes `bytes.slice()`, because pdf.js detaches the buffer it is given.
- `renderAll()` renders each page to a canvas at scale `S`, with a device-pixel-ratio cap of 2.
- `analyse(P)` reads two things for each page:
  - **Images:** it walks the operator list, tracking the current transform matrix (CTM) through `save`, `restore`, `transform` and form XObjects. Each image is the unit square under the CTM, which gives the image boxes.
  - **Text:** `getTextContent()` gives the text runs. Each run's font is guessed from the font name in `commonObjs` (Times, Helvetica or Courier; bold and italic from the name).
- `sample(P, rect)` reads the rendered canvas:
  - **Background colour:** the most common colour in a 3-pixel ring around the box. This is how the erase fill matches the background.
  - **Ink colour:** the inside pixel that differs most from the background. New text uses this colour.
- `baseK(font, bold, italic)` measures in the browser where the baseline sits inside a line box with `line-height: 1.2`. The on-screen text box and the saved text use the same value, so the text stays where the user put it.
- `build()` does the following:
  1. Loads the original bytes with `ignoreEncryption: true`.
  2. Draws all erase patches first, then all text.
  3. Converts coordinates with `vp1.convertToPdfPoint`, so rotated pages and non-zero MediaBoxes work.
  4. Replaces characters the standard fonts can't encode with `?` and counts them, so the user can be told.
- Undo keeps a stack of JSON snapshots of `items`, up to 150.
- On first load the app generates a sample PDF (garden update text and a bar-chart image), so it opens ready to try.

**Tools and keyboard shortcuts:**
- Select (V): drag to move. The red dot resizes a patch. Double-click text to edit it.
- Erase (R): drag a box over anything, or click an outlined image to erase it whole.
- Edit text (E): click existing text to replace it, click empty space to add new text, drag text to move it. Text is always drawn above erase patches.
- Del deletes the selection, Ctrl/Cmd+Z undoes, Esc deselects.

## Acceptance checks

Run these on the deployed site in desktop Chrome, then in Firefox or Safari.

1. The page loads and shows the sample document. The browser console shows no errors.
2. **Edit text:** click the heading "Spring Planting Update" and type " (edited)". The text keeps the same bold sans-serif font, size and position.
3. **Erase image:** every image is outlined. Click the chart and it's covered with the matching background.
4. **Add text:** click on the page, type two lines, then change the font, size, colour and bold.
5. Undo reverses each step in order.
6. **Save in Chrome:** the Save As dialog opens with the name `Sample document (edited).pdf`. Choose a folder and save. Open the file in a separate PDF viewer and check that every edit is there and the untouched content looks the same as before.
7. **Save in Firefox or Safari:** the file downloads to the Downloads folder, and the edits are in the file.
8. Open a real multi-page PDF of the user's and repeat steps 2–6.

## Known limits (tell the user; don't "fix" without asking)

- **Erasing is permanent.** Every page with an erase patch is flattened to a 3x JPEG on save, and the output is built as a brand-new PDF (untouched pages are copied across, links to other pages are dropped) so the erased page's original objects are not left in the file as hidden data. Verified by hashing the old page's content streams against the saved file. Flattened pages lose selectable text and links. There is no opt-out.
- **Fonts:** new text uses only the 14 standard PDF fonts (Latin-1 characters only). A possible future feature is uploading a custom TTF or OTF file, using `@pdf-lib/fontkit` and `doc.embedFont(bytes)`.
- **Edit text** skips rotated pages and slanted text. Erase and Add text still work there.
- Files with a password have to be unlocked first.

## Convert / Print (dropdown in the header)

- **Word (.docx), exact look:** each page of the *edited* PDF is rendered to a 2.5x JPEG and placed full-page behind an empty paragraph, one Word section per page at the PDF's page size. Layout is identical, but the text is part of the picture and not editable in Word. A truly editable, layout-perfect PDF-to-Word conversion is not possible in a browser-only app; use Word's own "Open PDF" or a server-side converter for that.
- **Print:** opens the edited PDF in a new tab for the browser's own print dialog.
- **Page images:** one PNG per page, zipped.
- **Plain text:** text of the document minus erased runs, plus edited/added text. Reading order is approximate.
- Needs JSZip 3.10.1 from cdnjs (pinned, like the other libraries).

## Start screen and saved session

The app opens blank. The last PDF and its edits are saved automatically in the browser's IndexedDB (key `last` in database `pdf-touchup`) and reopened on the next visit. "Close" clears it. Nothing leaves the browser. The undo history is not restored.
