# Old site inventory — https://jacobhanna97-art.github.io

Captured 2026-11-06 (America/Toronto). HTTP 200 on the homepage and on every asset listed below.
Single-page site built on the HTML5 UP "Read Only" template (jQuery + template CSS), customised with a navy accent colour. One page only (`index.html`); no other pages were linked.

## 1. Page metadata

- `<title>`: Jacob Hanna
- Viewport: `width=device-width, initial-scale=1, user-scalable=no`
- Stylesheet: `assets/css/main.css` (template CSS; imports Google Fonts Lato + Source Code Pro, and Font Awesome 5)
- Scripts: jquery, scrollex, scrolly, browser, breakpoints, util, main (template JS for the smooth-scroll nav and the mobile off-canvas menu)

## 2. Sections, in page order, with their exact text

### 2.1 Sidebar / header (`<section id="header">`)
Fixed panel on the **right** side of the screen on desktop (364 px wide at 1440 px viewport, full height, navy background). On phones it collapses into a dark top bar with a hamburger that slides the panel in from the right.

1. **Avatar image** — `images/Image3.jpeg`, shown as a tall oval (rounded, ~139×243 px on desktop).
2. **H1 (#logo)**: `Jacob Hanna` (links to `#`)
3. **Paragraph (italic)**: `Building this took a while... Atleast I did it.`
4. **Nav list** (`#nav`):
   - `About` → `#one` (marked active on load)
   - `Things I Can Do` → `#two`
   - `A Few Accomplishments` → `#three`
   - `Contact` → `#four`
5. **Footer icon row** (`ul.icons`):
   - LinkedIn icon → `https://www.linkedin.com/in/jacob-hanna01` (label text: `LinkedIn`)
   - Envelope icon → `mailto:jacob_hanna@gmail.com` (label text: `Email`)

### 2.2 Section One — About (`<section id="one">`)
1. **Full-width banner image** (`div.image.main`) — `images/Image5.png`, `alt=" object-position:center 35%;"` (the alt text is a stray CSS fragment, not a real description). Rendered 1076×347 px at 1440 px viewport, cropped with `object-fit: cover`.
2. **H2 (header.major)**: `Jacob Hanna` — navy, 3.5em
3. **Subtitle paragraph (bold, grey, 1.75em)**:
   `A website all about me...`
   `didn't think a resume could be this fun!`
4. **Body paragraph**:
   `Welcome to my homepage. The primary purpose of this site is for me to showecase my work and to publish files for all to enjoy. If you happen to find any bugs or typos in my files, projects, or the page itself, please let me know.`

### 2.3 Section Two — Things I Can Do (`<section id="two">`)
1. **H3**: `Things I Can Do`
2. **Paragraph**: `Here are a few things I excel at:`
3. **Feature-icon list** (`ul.feature-icons`, two columns on desktop, one on phone; each item has a navy filled circle with a white Font Awesome icon):
   - `fa-chart-line` — `Financial Modelling`
   - `fa-cube` — `Analyze Data & Trends`
   - `fa-users` — `Lead and Compete`
   - `fa-brain` — `Creative Problem Solving`
   - `fa-hourglass` — `Focus & Persistence`
   - `fa-hockey-puck` — `Never turning down a Leafs game`

### 2.4 Section Three — A Few Accomplishments (`<section id="three">`)
1. **H3**: `A Few Accomplishments`
2. **Paragraph**: `Over the past few years, I’ve built hands-on experience in finance, data analysis, and technology through projects and internships.`
3. **Three project articles** (`div.features > article`). Each article: image on the left (~374 px wide, vertically centred), text block on the right (~390 px wide); articles separated by a 3 px light-grey top border. On phone the image stacks above the text.

   **Article 1**
   - Image: `images/Image1.jpg` (link `href="#"`, no alt)
   - H4: `Quantitative ARIMA high frequency trading model`
   - P: `The goal of the model is to beat the market by predicting price movements with high accuracy. Rather than simply longing and holdings a stock over a given time period, by trading the asset.`
   - Button (navy, download icon): `Download PDF` → `files/ARIMA_Model_Report.pdf` (`download` attribute)
   - `Key features` (bold) + bullet list:
     - `Utilized Python, Pandas, and NumPy to clean and analyze large datasets`
     - `Implemented ARIMA model to forecast stock prices based on historical data`
     - `Developed a backtesting framework to evaluate model performance`

   **Article 2**
   - Image: `images/Image4.png` (link `href="#"`, no alt)
   - H4: `Economic Growth & Impacts of Corruption`
   - P: `This paper examines the relationship between economic growth and corruption, highlighting key findings and implications for policy.`
   - Button: `Download PDF` → `files/Economics_Corruption.pdf`
   - `Key features` + bullets:
     - `Analyzed corruption’s impact on economic growth using CPI, GDP, education, and healthcare data across 179 countries.`
     - `Found that corruption reduces education and healthcare efficiency, hindering long-term development.`
     - `Concluded that anti-corruption efforts and strong governance are critical to improving economic stability and growth.`

   **Article 3**
   - Image: `images/Image6.png` (link `href="#"`, no alt)
   - H4: `Kia Valuation Model`
   - P: `This model evaluates Kia’s value through three core methods—DCF, Public Comparables, and Precedent Transactions from both the buyer (Honda) and seller (Kia) perspectives, enabling negotiation ready insights for M&A strategy.`
   - Buttons: `Download PDF` → `files/Kia_Valuation_Model.pdf`; `Download xlsx` → `files/KIA_Valuation_Model.xlsx`
   - `Key features` + bullets:
     - `Built a fully dynamic model allowing valuation without hardocidng inputs, adaptable for any acquirer or investor scenario`
     - `Compared pessimistic (Honda) and optimistic (Kia) valuations, showing a share price range between $53.38 - $139.83`
     - `Integrated interactive football field charts and data visualization tools for user-driven, real time sensitivity testing of valuations assumptions`

### 2.5 Section Four — Contact Me (`<section id="four">`)
1. **H3**: `Contact Me`
2. **Form** `action="https://formsubmit.co/jacob_hanna01@outlook.com" method="POST"`
   - hidden `_captcha=false`
   - hidden `_subject=New message from your portfolio site`
   - hidden `_next=https://jacobhanna97-art.github.io/#thanks` (points at the OLD GitHub account)
   - hidden honeypot `_honey`
   - Fields: `Name` (text, required, half width) · `Email` (email, required, half width) · `Subject` (text, full width) · `Message` (textarea, 6 rows, required)
   - Buttons: `Send Message` (navy primary submit) · `Reset Form` (grey reset)

### 2.6 Section Five
Present in the source but fully commented out (template "Elements" demo page). Not rendered. Not carried over.

### 2.7 Footer (`<section id="footer">`)
- Light-grey band, small grey text: `© Untitled. All rights reserved.` (template default, never personalised)

## 3. Colour scheme (from `assets/css/main.css` and computed styles)

| Role | Value | Where |
|---|---|---|
| Accent / brand navy | `#0a3d62` (rgb 10,61,98) | Sidebar background; About H2; primary buttons (`Send Message`, `Download PDF/xlsx`); feature-icon circles; input focus border; link hover colour |
| Sidebar text | `#d2f2e9` (pale mint) | Sidebar paragraph and links |
| Sidebar tagline | `#d2f2e9`, italic | "Building this took a while…" |
| Sidebar icon links | `#b7eadc` | LinkedIn / Email icons |
| Sidebar name (H1) | `#ffffff` | "Jacob Hanna" in the sidebar |
| Nav active link | `#4acaa8` (template green, left over) | Only the active nav item; nav items also have a `#5ccfb1` 2 px top border and a white hover background |
| Mobile title bar | `#222` background, `#4acaa8` hamburger | Phone widths only |
| Page background | `#ffffff` | Body |
| Body text | `#888` (rgb 136,136,136) | Paragraphs, list items |
| Headings H3/H4 | `#777` | Section and project titles |
| Subtitle under About H2 | `#777`, bold | "A website all about me…" |
| Strong / labels | `#777` | "Key features" |
| Section dividers | `#f4f4f4`, 6 px top border on each `#main > section`; 3 px on each project article | Between sections / projects |
| Input borders | `#e4e4e4` 2 px | Form fields |
| Secondary button | transparent with `#e4e4e4` inset border, `#777` text; grey fill on hover | "Reset Form" |
| Footer | background `#fafafa`, text `#c0c0c0` | Copyright band |

## 4. Typography

- Body / inputs: `"Lato", sans-serif`, 400, 13pt base (computes to 17.33 px on desktop, 16 px on phone), line-height 1.75em, colour `#888`
- Headings: Lato 700, colour `#777`, line-height 1em
  - Sidebar H1: 1.75em (30 px), white
  - About H2: 3.5em (60 px), navy `#0a3d62`
  - About subtitle P: 1.75em, bold, `#777`
  - H3: 1.75em (30 px)
  - H4: 1.25em (21.7 px)
- Buttons: Lato 700, white on navy, 2.75em tall, small radius (4 px), no letter-spacing, 0.9em font
- Code: `"Source Code Pro", monospace` (unused on the page)
- Icons: Font Awesome 5 Free (solid) and Brands
- Fonts are loaded from Google Fonts (`Lato:400,400italic,700,700italic|Source+Code+Pro:400`)

## 5. Layout

**Desktop (≥ ~1280 px):** two-column. `#main` fills the left 1076 px; `#header` is a fixed 23em (364 px) navy column on the far right, full viewport height, text centred. Content containers are ~780 px wide with 148 px left gutter. Section order top→bottom: banner image → About → Things I Can Do → A Few Accomplishments → Contact Me → footer. Page height 4389 px at 1440×900.

**Phone (390 px):** sidebar hidden off-canvas; a 44 px dark `#titleBar` (background `#222`) sits at the top with "Jacob Hanna" and a hamburger. Everything else is one column: banner, About, skills (one per row), projects (image above text, full-width buttons), form (one field per row), footer. Page height 4860 px.

## 6. Every image on the page

| # | URL | Where it appears | Pixel size | Type | Bytes | SHA-256 | What it shows |
|---|---|---|---|---|---|---|---|
| 1 | `https://jacobhanna97-art.github.io/images/Image3.jpeg` | Sidebar avatar (oval) | 384×672 | JPEG | 45,442 | `c46404259611ace90d5cd4ea60a89904bf1d4cbae12deb229a12887ae1f0657f` | **Jacob's headshot** — grey quarter-zip, white collar, navy striped tie, plain light background |
| 2 | `https://jacobhanna97-art.github.io/images/Image5.png` | Full-width banner at top of About | 2560×1206 | PNG | 3,126,926 | `f8451acb29201d4d6f853774e4c2113cdd4aa07187af1b6655ff345af20d6131` | Classroom photo, Jacob at a laptop on the right in conversation |
| 3 | `https://jacobhanna97-art.github.io/images/Image1.jpg` | Project 1 thumbnail (ARIMA) | 2994×1630 | JPEG | 428,221 | `0009576866c6ba0a1bd0a46bf07ee0f565d4cf8f65d54b88b07952877f5193e3` | Screenshot of a dark Streamlit dashboard titled "VWAP Trade Summary — 1-Minute (Ex-Ante ↔ Dynamic) — Guarded & Exact", per-ticker slippage chart and table |
| 4 | `https://jacobhanna97-art.github.io/images/Image4.png` | Project 2 thumbnail (Corruption) | 512×273 | PNG | 20,688 | `ba7903181893414d2eaab8e87719c699337dfeac542383016878dc7743d8f285` | Stata summary-statistics output for CPI (179 obs, mean 42.84) |
| 5 | `https://jacobhanna97-art.github.io/images/Image6.png` | Project 3 thumbnail (Kia) | 1602×1042 | PNG | 214,428 | `a30307c8be46b6373fe162d2c37d95bb9484846c52429bac2f593ae6090d318e` | Excel screenshot "DCF Model - Seller Case", 2023A–2029F |

No CSS background images are used (the only `url()` in the CSS is an inline SVG for the select-box arrow). No favicon is set.

## 7. Downloadable files linked from the page

| URL | Linked from | Bytes | SHA-256 |
|---|---|---|---|
| `files/ARIMA_Model_Report.pdf` | Project 1 "Download PDF" | 666,018 | `03a9f0df22663567d0a74ba2682bda6bebecb37ddb09e6875c84023ac97d98ef` |
| `files/Economics_Corruption.pdf` | Project 2 "Download PDF" | 605,475 | `cc61abb4dac827cc8682592aa6c43f830eca3b5d6faec63aadd7a51141ca348f` |
| `files/Kia_Valuation_Model.pdf` | Project 3 "Download PDF" | 1,075,837 | `f8aaf92ad4630ad027ccd2896eebf7c7269e8d30c99334978166db559fabe48c` |
| `files/KIA_Valuation_Model.xlsx` | Project 3 "Download xlsx" | 315,332 | `81e114708409f77d42d953b5a39ce66524b775d6b1cc2d8bed3f905264c1cb47` |

## 8. Every link on the page

| Text / element | href | Type |
|---|---|---|
| Sidebar H1 "Jacob Hanna" | `#` | internal (top) |
| About | `#one` | internal anchor |
| Things I Can Do | `#two` | internal anchor |
| A Few Accomplishments | `#three` | internal anchor |
| Contact | `#four` | internal anchor |
| LinkedIn icon | `https://www.linkedin.com/in/jacob-hanna01` | external — social |
| Email icon | `mailto:jacob_hanna@gmail.com` | email |
| Project 1 image | `#` | dead link |
| Download PDF (ARIMA) | `files/ARIMA_Model_Report.pdf` | file |
| Project 2 image | `#` | dead link |
| Download PDF (Corruption) | `files/Economics_Corruption.pdf` | file |
| Project 3 image | `#` | dead link |
| Download PDF (Kia) | `files/Kia_Valuation_Model.pdf` | file |
| Download xlsx (Kia) | `files/KIA_Valuation_Model.xlsx` | file |
| Form action | `https://formsubmit.co/jacob_hanna01@outlook.com` | third-party form relay |
| Form `_next` | `https://jacobhanna97-art.github.io/#thanks` | points at the old GitHub account |

No GitHub profile link, no project repo links, no resume link, no phone number exist on the old site.

## 9. Contact details found

- Email (sidebar icon): `jacob_hanna@gmail.com`
- Email (contact-form destination): `jacob_hanna01@outlook.com`
- LinkedIn: `https://www.linkedin.com/in/jacob-hanna01`

Note: the two email addresses on the old site differ from each other. Both are carried over exactly as they were; see the final message for the question about which one you want.

## 10. Things worth knowing before rebuilding

- Project 1 is labelled "Quantitative ARIMA high frequency trading model", but its thumbnail is a VWAP execution dashboard screenshot and its PDF is byte-identical to `Projects/MGT435/Assignement 1/MGT435 Submission/MGT435 Assignment 1.pdf` in your folder. The PDF's actual content decides the card text (see the project fact list).
- Typos in the old text: "Atleast", "showecase", "hardocidng", "longing and holdings". Fixed in the rebuild.
- The footer "© Untitled" was never personalised.
- The nav active colour (`#4acaa8` green) is a leftover of the template's default palette and clashes slightly with the navy; everything else was recoloured to navy.
- The banner image's alt attribute contains a CSS fragment instead of a description.
- All three project images link to `#` (nowhere).
