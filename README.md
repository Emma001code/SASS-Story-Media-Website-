# StoryCast

StoryCast is an accessible microsite for audio and video storytelling. It’s built with semantic HTML, Sass, and no frameworks just vanilla CSS and a bit of JS if needed. The site is designed so everyone can use it: captions and transcripts are provided, keyboard navigation works, and contrast and focus states meet WCAG 2.1 AA.

---

## Project structure

```
/
├── index.html              # Home: intro + featured story cards (6 stories)
├── about.html              # About / Access: mission, accessibility, how to use
├── stories.html            # Stories hub: Story 1 with “Watch related stories” column
├── story/
│   ├── story-1.html        # Video story (e.g. AI / Vlad Tenev)
│   ├── story-2.html … story-6.html   # Other stories (video or audio-only)
├── sass/
│   ├── main.scss           # Entry point; @use partials and base styles
│   ├── _colors.scss        # Color tokens (brand, text, bg, focus)
│   ├── _typography.scss    # Font family, sizes, weights, line-height
│   ├── _spacing.scss       # Spacing scale + container width
│   ├── _layout.scss        # Header, nav, main, story-page layout, intro, grid, footer
│   └── _components.scss    # Cards, video/audio blocks, transcript, about page
├── css/
│   └── main.css            # Compiled from Sass (do not edit by hand)
├── assets/
│   ├── media/              # Videos, audio, thumbnails, speaker images
│   └── transcripts/        # WebVTT captions (.vtt) and transcript text
└── README.md               # This file
```

**Pages:** Home (`index.html`), About (`about.html`), Stories hub (`stories.html`), and one story page per story (`story/story-1.html` … `story-6.html`). The Stories page shows the first story plus a “Watch related stories” column that hides when you open the transcript.

---

## How we met the accessibility requirements

We aimed for WCAG 2.1 AA and keyboard/screen-reader usability. Here’s what’s in place:

- **Semantic HTML** — Each page uses `<header>`, `<main>`, `<nav>`, `<article>`, `<section>`, `<figure>`, `<figcaption>`, and `<aside>` where they fit. Headings follow a clear hierarchy (one `<h1>` per page, then `<h2>` for sections). Story cards are `<article>` with a list role so structure makes sense to assistive tech.

- **Media** — Video stories use `<video>` with `<track kind="captions">` (WebVTT). Audio-only stories use `<audio>` only. Every story has a full transcript on the page (in the DOM), so screen readers can read it. `<figcaption>` and `aria-label` describe the media where helpful.

- **Keyboard** — You can reach every link and control with Tab. There are no keyboard traps. “Read transcript” / “Hide transcript” work via links and `#transcript` so they’re keyboard and screen-reader friendly.

- **Focus** — Focused elements get a visible 2px outline (brand color). The skip link (“Skip to main content”) is hidden until it receives focus, so keyboard users can jump straight to the main content.

- **Contrast** — Text and interactive elements use the Sass color tokens. We kept contrast in mind (e.g. dark text on white, brand red on white) so it meets WCAG 2.1 AA.

- **ARIA** — used `aria-label` on the main nav, `aria-labelledby` to tie sections to their headings, and `role` where it clarifies (e.g. `role="list"` / `role="listitem"`). 

So in short: captions/transcripts for media, keyboard support, visible focus, semantic structure, and contrast are all covered so the site aligns with the project’s accessibility goals.

---

## Running the site locally

1. **Clone or download** the repo and open the folder.

2. **View in a browser**  
   Open `index.html` in your browser (double-click or “Open with” your browser). All paths are relative, so you don’t need a server. From the home page you can go to About, Stories, or any story.

3. **Recompile Sass after editing styles**  
   From the project root run:
   ```bash
   sass sass/main.scss css/main.css
   ```
   If `sass` isn’t installed globally, use:
   ```bash
   npx sass sass/main.scss css/main.css
   ```
   If you delete `css/main.css`, running the same command will generate it again from the Sass source. Don’t edit `main.css` by hand—it gets overwritten when you compile.
   ```
   All files were stored relatively as expected so you can clone and load the index.html using your live server to view the project.

**StoryCast**