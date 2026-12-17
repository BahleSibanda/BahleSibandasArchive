# The Personal Archive: portfolio

A library-themed portfolio. Each project is a book on a shelf.

## Structure
```
index.html        page shell, header, footer
css/style.css     all styling (colour tokens are at the top, in :root)
js/main.js        content (the B array) and page rendering
images/           your photos and screenshots
```

## Preview
Open the folder in VS Code, install the **Live Server** extension, right-click `index.html` and choose **Open with Live Server**.

## Add your images
Put files in `images/` using these names (JPG by default):
- `home-bg.jpg`: the painted background of the home page (already included)
- `home-1.jpg` to `home-4.jpg`: the four stamps on the home page background
- `portrait.png`: your photo. It appears on the About page ticket (black-and-white halftone by default) and on the Elsewhere library card (in colour). To use a different file name, or full colour on the About page, change `PORTRAIT` and `PORTRAIT_HALFTONE` just above `about()` in `js/main.js`
- `paper-m.jpg` and `paper-s.jpg`: the paper texture used on project pages and the library card (already included)
- `absa-1.jpg` to `absa-4.jpg`
- `encoded-1.jpg` to `encoded-4.jpg`
- `ventsafe-1.jpg` to `ventsafe-4.jpg`
- `move-1.jpg` to `move-4.jpg`
- `writing-1.jpg` to `writing-4.jpg`

Each number is one stamp on the project page, in stage order. A missing image falls back to a plain colour stamp. For PNG or WebP files, add entries to `IMG` in `js/main.js`, e.g. `IMG['absa-1']='images/absa-1.png';`. Keep images under about 300 KB each.

## Edit content
- Project titles, contents lists and stage text: the `B` array at the top of `js/main.js`
- Text under each Contents heading: in the `toc` list of a project, each entry is `['Heading','Your text here']`. Leave the second part as `''` to show just the heading. Use `\n` inside the text to start a new paragraph.
- Spine colours, sizes and lean: the `S` array in `js/main.js`
- Practice tickets on the About page: the `P` array in `js/main.js`
- Project links: add `links:[['Label','https://...']]` to a project in `js/main.js`; it appears under "Project links" on that book page
- Screens gallery: add `shots:[['images/file.jpg','Title','Caption','Alt text']]` to a project in `js/main.js`; they appear under "The screens" and enlarge on click
- Elsewhere library card: the `LINKS` object above `elsewhere()` in `js/main.js` holds your LinkedIn, GitHub, Substack and Figma URLs. A row only appears when its URL is filled in

## Publish with GitHub Pages
1. Commit and push to a GitHub repository.
2. Repository **Settings → Pages**: deploy from branch `main`, folder `/ (root)`.
3. Your site appears at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Paper textures
Book covers (and the coloured blocks on stamps) use `images/paper-blue.jpg` (ABSA), `paper-red.jpg` (Encoded Narratives), `paper-green.jpg` (VentSafe), `paper-pink.jpg` (Move!) and `paper-yellow.jpg` (Words & Other Things). The colour-to-texture map is `TXM` in `js/main.js`.

## Email
The "Say hello" row on the Elsewhere page uses `EMAIL` just above `LINKS` in `js/main.js`.
