# Personal website

A single-page static website with native HTML collapsible sections, no JavaScript and no external dependencies. No picture is included.

## Preview
Keep `index.html` and `style.css` in the same folder and open `index.html` in a browser. Alternatively, run `python3 -m http.server 8000` in that folder and visit `http://localhost:8000`.

## Edit
- `index.html` contains the text, links, publications and events.
- `style.css` contains the visual design. The variables at the top control colors, font and width.
- Each `<details>` contains a clickable `<summary>` and the content below it. Add `open` to a `<details>` tag to expand it initially. Remove `open` to close it initially. The sections are independent.
- Copy a publication `<article>` or an event `<li>` to add an entry. Copy a year `<details>` to add another year of talks.

## Deploy
Back up the current GitHub Pages site. Place `index.html` and `style.css` in the root of the configured publishing source (often the repository's main branch). If the existing site uses a generator, check its build settings before replacing anything. Commit the files and verify the live site.

## Sources and choices
- Content and links: https://pgcastioni.github.io/ (content dated April 2026). Biography lightly rewritten; presentation and publication records retained. The official journal name Communications Physics is used. No unsupported CV, teaching, academic career or preprint entries were added. The Stockholm seminar title and second poster year were not specified in the source and are left unspecified.
- Requested reference: https://francesco-ferraro.github.io/ could not be retrieved. The CSS is an independent minimalist interpretation rather than an exact visual replica.
- Biography and contacts remain visible; research opens by default; publications, talks and posters start collapsed. The newest year of talks is open inside its parent section. No publication or appointment updates beyond the supplied source were added.
