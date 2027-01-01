# Wavecore for iPhone and iPad: website

Published with GitHub Pages at <https://aliendept.github.io/Wavecore-Support/>. The app and the App Store link to this address and to `privacy.html`, so both have to stay.

| File | Content |
|---|---|
| `index.html` | Home page |
| `help.html` | Help and contact |
| `privacy.html` | Privacy policy |
| `404.html` | Shown for addresses that do not exist |
| `style.css`, `glass.js` | The look, the moving background and the stack of cards |
| `fonts/` | Dimica, under the SIL Open Font License |
| `images/` | Screenshots and the icon |

Plain HTML, CSS, and one script. There is no build step, and the pages load nothing from other servers. The pages of this site and of Wavecore for Mac melt into each other with cross-document view transitions, which works because both have the same origin.

When `style.css` or `glass.js` changes, raise the number behind `?v=` in all four pages. When the privacy policy changes, its date changes as well.
