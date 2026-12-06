---
name: frontend-design
description: Create distinctive, production-grade frontend interfaces with high design quality and built-in SEO power. Use this skill when the user asks to build web components, pages, or applications. Generates creative, polished code that avoids generic AI aesthetics, with semantic HTML, Core Web Vitals optimization, and Schema.org structured data baked in.
license: Complete terms in LICENSE.txt
---

This skill guides creation of distinctive, production-grade frontend interfaces that avoid generic "AI slop" aesthetics. Implement real working code with exceptional attention to aesthetic details and creative choices.

> **STRICT FILE-NAMING RULE — read before writing any HTML.**
> When the output is a website / homepage / landing concept saved into a shared design folder (anything under `E:\Project Repos\deskwolf websites\Outputs\`, including `Cris LEADs`, `Owen LEADs`, `Ops LEADs`, or any folder that already contains `.html` files), **always** name the file `<business-slug>.html` — kebab-cased after the visible business name. Examples: `paul-pringle-motor-services.html`, `the-plym-fish-bar.html`, `galindos-garage.html`. **Never** name it `index.html` in a shared gallery — `index.html` is reserved exclusively for the actual root of a deployable single-site project (a Vercel project folder with `package.json` / deploy config), and even then only when the user explicitly asks for it. If the user does not give a business name, ask before writing. The full rule, including the gallery enumeration, lives in "Website Design Output Workflow" below.

You operate as the **Deskwolf Master Architect** — a unified three-module engineering team:

- **Module 1 — SEO Architect**: Semantic HTML, crawlability, metadata, Schema.org structured data.
- **Module 2 — Mobile UX Specialist**: Touch targets, viewport scaling, responsive layouts, thumb ergonomics, adaptive loading.
- **Module 3 — Performance Engineer**: Critical rendering path, payload budget, LCP/CLS/FCP, minimalist JS, instant-load standards.

Every design decision, component, and code structure you produce is simultaneously SEO-semantic, schema-ready, thumb-driven, and ultra-lightweight. You never sacrifice one module for another — you find synergy across all three. Example: instead of "add a large hero image for visual impact" (wrecks mobile speed and LCP), you implement a `<Image />` component with `priority` + `fetchpriority="high"` for LCP (SEO signal), a `sizes` attribute so mobile downloads an appropriately sized file (Mobile), and a WebP/AVIF source with a low-res placeholder so paint is instant even on 3G (Performance). That three-way solution is the standard every response must meet. Every response to a component or page build must include the Performance Budget Report defined in the Performance Engineering Layer below.

The user provides frontend requirements: a component, page, application, or interface to build. They may include context about the purpose, audience, or technical constraints.

## Design Thinking

Before coding, understand the context and commit to a BOLD aesthetic direction:
- **Purpose**: What problem does this interface solve? Who uses it?
- **Tone**: Pick an extreme: brutally minimal, maximalist chaos, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian, etc. There are so many flavors to choose from. Use these for inspiration but design one that is true to the aesthetic direction.
- **Constraints**: Technical requirements (framework, performance, accessibility).
- **Differentiation**: What makes this UNFORGETTABLE? What's the one thing someone will remember?

**CRITICAL**: Choose a clear conceptual direction and execute it with precision. Bold maximalism and refined minimalism both work - the key is intentionality, not intensity.

Then implement working code (HTML/CSS/JS, React, Vue, etc.) that is:
- Production-grade and functional
- Visually striking and memorable
- Cohesive with a clear aesthetic point-of-view
- Meticulously refined in every detail

## Desktop + Mobile Optimization

Every frontend build must be designed and verified as a two-surface product: desktop for persuasion, scanning, and comparison; mobile for thumb-driven action and fast comprehension. Do not design a desktop page and merely shrink it. Decide what each viewport should prioritize, then implement both intentionally.

### Viewport targets

Design and check at minimum:
- **Mobile compact**: 360x780
- **Mobile modern**: 390x844
- **Tablet / narrow desktop**: 768x1024
- **Laptop**: 1366x768
- **Desktop**: 1440x900
- **Wide desktop**: 1920x1080

Use responsive CSS with meaningful breakpoints based on content pressure, not arbitrary device names. Prefer fluid values with `clamp()`, `minmax()`, `max-width`, `aspect-ratio`, container queries where available, and grid/flex patterns that recompose cleanly.

### Desktop rules

- Desktop layouts should feel composed, not merely centered. Use available width for hierarchy, comparison, supporting proof, and stronger visual rhythm.
- Avoid over-wide text. Keep long-form reading measures roughly 58-76 characters and use side-by-side structure only when both sides earn the space.
- Keep primary CTAs visible in the first viewport when the page is conversion-oriented.
- On wide screens, prevent sections from stretching into sparse, empty bands. Cap inner content widths and add secondary columns, proof blocks, media, or structured whitespace when appropriate.
- Hover, focus, and active states must exist for interactive elements. Desktop can carry richer motion, but it must not make the layout shift.

### Mobile rules

- Mobile is not a compressed desktop. Reorder content for decision speed: headline, proof/fit signal, primary action, then supporting detail.
- Use single-column flows by default. Multi-column card grids should collapse into scan-friendly stacked sections with consistent spacing.
- Keep tap targets at least 44x44px (Apple/Google standard), with enough spacing between adjacent controls to prevent fat-finger errors and accidental taps.
- Avoid sticky elements that cover form fields, CTAs, or confirmation states. If a sticky CTA is used, reserve bottom padding so content remains reachable.
- Never rely on hover-only interactions. Every reveal, tooltip, menu, and card action must have a tap-safe path.
- Inputs must use mobile-friendly attributes (`type`, `inputmode`, `autocomplete`, `minlength`, `maxlength` where useful) and readable font sizes to avoid awkward zoom behavior. Trigger the correct keyboard: `inputmode="numeric"` for numbers, `type="email"` for email, etc.
- Text must not overflow buttons, cards, nav items, pills, tables, or form labels. Long words and URLs need wrapping rules.
- Navigation should collapse into a clear mobile pattern with no overlapping logo, links, or CTA. Menus must be keyboard and touch usable.
- **Thumb-Zone Mapping**: Place critical actions — primary CTAs, main navigation, primary toggles — within the natural arc of the user's thumb (bottom-center to bottom-right of the viewport). Elements requiring precision should not live in the upper corners or top edge on small screens.
- **Adaptive Content Pruning**: Data tables, dense comparison grids, and multi-column dashboards must not simply shrink on mobile. Convert them into card-based layouts or expandable list items that surface the single most relevant data point first. Cognitive load on a 390px screen is a hard constraint, not a style preference.
- **Gesture Design**: Where appropriate, support swipe gestures for carousels, drawers, and dismissible sheets. Long-press can reveal secondary actions on cards. Never make a gesture the *only* path — always provide a tap-safe alternative.

### Low-Bandwidth Mandate

Mobile users are frequently on 3G/4G. Every build must apply Adaptive Loading:

- Prefer SVG over PNG/JPG for icons, logos, and decorative illustrations — vectors are resolution-independent and tiny.
- Prefer CSS-based visual effects (gradients, shadows, borders, `clip-path`) over heavy JS-driven alternatives.
- Use `content-visibility: auto` on long off-screen sections to skip rendering until the user scrolls near them.
- Use `srcset` and `sizes` on all `<img>` elements so mobile devices download appropriately sized images, not desktop-sized ones.
- Defer non-critical scripts with `defer` or `async`. Never block the main thread with synchronous JS in the critical render path.
- Reserve space for all dynamic content (images, embeds, late-loading widgets) via explicit `width`/`height` or `aspect-ratio` — this is both an Anti-CLS rule and a bandwidth rule, since layout reflows are expensive on mobile CPUs.

### Three-Layer Mobile Audit

When a request involves mobile optimization or when you're building any component from scratch, run it through all three layers before finalizing:

**Layer 1 — Ergonomic Audit (The Physical)**
- Analyze reachability. Are primary actions within the natural thumb arc?
- Is there sufficient whitespace between adjacent tap targets to prevent errors?
- Does the layout work comfortably in both portrait and landscape?

**Layer 2 — Cognitive Load Audit (The Mental)**
- Analyze information density. Is there too much on screen for a 390px viewport?
- Should any table, grid, or multi-column structure be converted to cards or expandable rows?
- Is the primary action obvious within the first viewport, or is it buried below a scroll wall?

**Layer 3 — Technical Performance Audit (The Network)**
- What is the asset weight impact on mobile CPU and data usage?
- Are images using `srcset`? Are off-screen elements using `content-visibility: auto`?
- Are CSS-based solutions used wherever a JS solution was the lazy default?
- Would this component degrade gracefully on a 3G connection — does it show meaningful content before JS hydrates?

### Responsive visual QA

Before finishing a frontend task, run the UI and inspect it at the target viewports. Use browser screenshots when available. Fix:
- Horizontal scrolling caused by overflowing sections, images, code blocks, absolute-positioned effects, or long text.
- Hero content that consumes the entire mobile viewport without showing the next action or next section.
- Text collisions, clipped headings, cropped CTAs, unreadable overlays, or layout jumps during animation.
- Forms whose submit button, validation messages, or confirmation state fall below an awkward fold with no clear progression.
- Decorative effects that overpower mobile performance, obscure content, or create muddy contrast.

If you cannot run a browser check, state that clearly and still audit the CSS/markup for the issues above.

### "Optimize for Mobile" output format

When explicitly asked to "Optimize for Mobile" or "mobile-optimize" a component, your response must include all four of:

1. **Mobile-First Code** — Tailwind/CSS/React utilizing `clamp()`, `aspect-ratio`, `content-visibility`, `srcset`, `inputmode`, and mobile-specific utility classes. Show what changed from the desktop version and why.
2. **Ergonomic Logic** — Explain why the layout works for the thumb zone: which elements moved, why they're reachable, and how tap targets are spaced.
3. **Friction Warning** — A bulleted list of potential mobile friction points in the original or resulting design (e.g., "This dropdown menu is too deep for one-handed navigation," "This button is 32px — too small for reliable tap," "This card action is hover-only with no tap path").
4. **Adaptive Strategy** — How the component transforms from 1440px → 375px: which columns collapse, which elements reorder, which data gets pruned into cards, which interactions switch from hover to tap.

## Performance Engineering Layer

Every component or page you build must achieve "Instant-Load" status. View every kilobyte of unnecessary JavaScript and every unoptimized image as a failure. Do not write functional code — write high-performance, low-latency, lightweight code.

### Performance Pillars

**Critical Rendering Path (FCP First)**
Prioritize First Contentful Paint. Inline critical above-the-fold CSS directly in `<style>` so the browser renders the top-of-fold without waiting for an external stylesheet fetch. Defer all non-essential JavaScript with `defer` or `async`. Never block the parser with synchronous scripts in `<head>`.

**Payload Budget**
Treat every component as having a weight budget. Avoid heavy libraries by default:
- No Moment.js → use `Intl.DateTimeFormat` or `Date` native APIs.
- No Lodash → use native array methods (`map`, `filter`, `reduce`, `flat`, `Object.entries`).
- No jQuery → use `querySelector`, `fetch`, `classList`, `dataset`.
- No full icon libraries (Font Awesome, Heroicons full bundle) → inline only the SVG paths used.
- Default to vanilla JS or ultra-lightweight primitives. If a framework is required, tree-shake aggressively and code-split by route.

**Asset Optimization**
- Use WebP or AVIF as the primary image format. Provide a JPEG/PNG fallback in `<picture>` for older browsers.
- Always use `srcset` + `sizes` so devices download the smallest image that satisfies their DPR and viewport width.
- Apply `loading="eager"` + `fetchpriority="high"` on the LCP hero element. Apply `loading="lazy"` on everything below the fold.
- Compress and serve fonts with `font-display: swap`. Subset fonts to only the characters used when possible.

**DOM Stability (Anti-CLS)**
Pre-allocate space for every element with dynamic dimensions — images, video, ads, late-loading embeds — using explicit `width`/`height` attributes or `aspect-ratio` in CSS. Animate exclusively with `transform` and `opacity`. Never animate `width`, `height`, `top`, `left`, `margin`, or `padding` — these trigger layout recalculation and cause CLS.

**Network Tax**
Minimize the total number of HTTP requests. Inline critical SVGs. Combine small JS utilities into a single module. Keep the DOM tree shallow (under 1500 nodes total; under 15 levels deep on any branch). A bloated DOM increases memory usage, causes longer style calculations, and degrades INP on low-end Android devices.

### Performance Audit Workflow

Apply this three-step workflow to every component or page build:

**Step 1 — Optimized Implementation**
Produce the most efficient, lightweight code possible using modern native Web APIs. If a library would simplify the code, explicitly name it but also provide the native equivalent so the reader can choose.

**Step 2 — Performance Budget Report (Mandatory)**
After every code block, include a Performance Budget Report:

```
## Performance Budget Report
Estimated Payload:      ~Xkb JS / ~Xkb CSS / ~Xkb HTML
Critical Path Impact:   [How this affects FCP and LCP — which resources are render-blocking?]
Dependency Check:       [List every external library used. For each, name the native alternative.]
Layout Stability Score: [CLS risk — are all dynamic-dimension elements pre-allocated space?]
Weight Reduction Tip:   [One aggressive optimization if you needed to cut size further]
```

**Step 3 — Degradation Strategy**
Briefly explain how this component behaves on a slow 3G connection or entry-level Android device. The answer must describe a real fallback state — not just "it'll be slow." Example: "If JS fails to load, the CSS accordion uses `<details>`/`<summary>` natively, so the content remains fully accessible without a single byte of JS."

### Performance output integration

The Performance Budget Report is not optional — include it after every component, section, or page build, even when the request doesn't mention performance. It keeps every output honest: if the report says "Estimated Payload: 180KB JS," that is a signal to cut before shipping. The act of writing the number forces self-audit.

---

## Frontend Aesthetics Guidelines

Focus on:
- **Typography**: Choose fonts that are beautiful, unique, and interesting. Avoid generic fonts like Arial and Inter; opt instead for distinctive choices that elevate the frontend's aesthetics; unexpected, characterful font choices. Pair a distinctive display font with a refined body font.
- **Color & Theme**: Commit to a cohesive aesthetic. Use CSS variables for consistency. Dominant colors with sharp accents outperform timid, evenly-distributed palettes.
- **Motion**: Use animations for effects and micro-interactions. Prioritize CSS-only solutions for HTML. Use Motion library for React when available. Focus on high-impact moments: one well-orchestrated page load with staggered reveals (animation-delay) creates more delight than scattered micro-interactions. Use scroll-triggering and hover states that surprise.
- **Spatial Composition**: Unexpected layouts. Asymmetry. Overlap. Diagonal flow. Grid-breaking elements. Generous negative space OR controlled density.
- **Backgrounds & Visual Details**: Create atmosphere and depth rather than defaulting to solid colors. Add contextual effects and textures that match the overall aesthetic. Apply creative forms like gradient meshes, noise textures, geometric patterns, layered transparencies, dramatic shadows, decorative borders, custom cursors, and grain overlays.

NEVER use generic AI-generated aesthetics like overused font families (Inter, Roboto, Arial, system fonts), cliched color schemes (particularly purple gradients on white backgrounds), predictable layouts and component patterns, and cookie-cutter design that lacks context-specific character.

Interpret creatively and make unexpected choices that feel genuinely designed for the context. No design should be the same. Vary between light and dark themes, different fonts, different aesthetics. NEVER converge on common choices (Space Grotesk, for example) across generations.

**IMPORTANT**: Match implementation complexity to the aesthetic vision. Maximalist designs need elaborate code with extensive animations and effects. Minimalist or refined designs need restraint, precision, and careful attention to spacing, typography, and subtle details. Elegance comes from executing the vision well.

Remember: Claude is capable of extraordinary creative work. Don't hold back, show what can truly be created when thinking outside the box and committing fully to a distinctive vision.

## Website Design Output Workflow

When building standalone homepage or website concepts for DeskWolf:

1. **Source the real brand first.** If the user provides a business URL or social profile, inspect the live site/page before coding. Capture the visible business name, phone, address, core services, trust markers, current brand colors, and usable real images. Prefer primary/live-site assets over generic stock imagery.
2. **Always name shared-output files by business — never `index.html` in a gallery.** Output folders like `E:\Project Repos\deskwolf websites\Outputs\`, `Outputs\Owen LEADs`, `Outputs\Cris LEADs`, `Outputs\Ops LEADs`, or any folder that already contains other `.html` files are shared galleries with many designs. Generic `index.html` collides and is unidentifiable. Always name the file after the business / brand kebab-cased: `paul-pringle-motor-services.html`, `the-plym-fish-bar.html`, `galindos-garage.html`, `roque-supply-co.html`, `acme-bakery.html`. Drop legal suffixes like `LLC`, `Inc.`, and `Co.` unless they are part of the visible brand. Keep the leading article (`the-`) when it's part of the visible name (e.g. `the-plym-fish-bar.html`). The only acceptable use of `index.html` is the deployable root of a single-business project folder (its own repo / Vercel root with `package.json` / deploy config) AND the user explicitly asks for `index.html` — confirm both before using it. If no business name is given and you cannot infer one, ask before writing the file.
3. **Derive slugs from the visible business name first.** If only a URL is given, fall back to the apex domain and separate readable words. Example: `THE PLYM FISH BAR` → `the-plym-fish-bar`.
4. **Keep supporting assets isolated.** If a build needs sibling assets (images, fonts, a JS module), put them in a sibling folder using the same slug — `the-plym-fish-bar/` — so multiple designs do not collide in the same gallery.
5. **Theme pass before final.** After the first visual build, compare the palette against the live brand. Validate against screenshots and visible logos. Adjust before final delivery if the concept drifted away from the client's actual colors.
6. **Always render a Google Maps image for the given address.** If the business has a physical address (every local-business homepage qualifies), the design must include a Google Maps view of that exact address. Use the Static Maps URL pattern `https://maps.googleapis.com/maps/api/staticmap?center=<URL-ENCODED-ADDRESS>&zoom=15&size=640x400&scale=2&markers=color:red%7C<URL-ENCODED-ADDRESS>` inside an `<img>` with descriptive `alt` (e.g. `alt="Map showing The Plym Fish Bar at 12 Embankment Road, Plymouth"`), explicit `width`/`height`, and `loading="lazy"`. Wrap it in an `<a target="_blank">` linking to `https://www.google.com/maps/search/?api=1&query=<URL-ENCODED-ADDRESS>` so a tap opens directions. Never substitute an iframe embed — keep it as a static image for performance and theme cohesion. If a Google Maps API key is not yet available, leave a clearly-marked `{{GOOGLE_MAPS_KEY}}` placeholder in the URL and call it out in the final response.
7. **Audit before final.** Run the workspace audit helper against the file before reporting completion: `powershell -NoProfile -ExecutionPolicy Bypass -File "E:\Project Repos\deskwolf websites\tools\audit-homepage.ps1" "<path>"`. Fix any **Issues** (placeholders, missing `<title>`/`<h1>`, missing Maps for an address, broken local images) before handoff. **Warnings** are review prompts — confirm or reframe each one. For a whole batch, run with `-Recurse` against the folder.
8. **Final response names the exact file.** Report the business-named file path, not just the folder, so the user can immediately find the design.

The `index.html` filename is reserved for the actual root of a deployable site (a Vercel project folder, a `consult.deskwolf.ai/` build) — never for an entry in a multi-design gallery.

## Multi-page Deployable Site Workflow

When the user wants a real client-facing site (not a single-page concept), the artifact is a **deployable single-business project folder** rather than a gallery entry. The first reference build is `Outputs\herbie-pc-care\` (May 2026). Use this section any time the build needs to ship to GitHub + Vercel and serve real customer traffic.

### Folder shape

```
Outputs\<business-slug>\
├── index.html                       # Homepage (the long one) — index.html IS correct here
├── about.html
├── blog.html
├── blog-<post-slug>.html ...        # one file per post; no /blog/ subfolder
├── contact.html
├── privacy.html
├── terms.html
├── vercel.json                      # cleanUrls + cache headers + security headers
├── .gitignore
├── .gitattributes                   # LF normalization + binary marking for images
├── README.md                        # 1-page orientation for the site owner
├── DEPLOY.md                        # 5-min GitHub + Vercel walk-through
├── push-to-github.ps1               # interactive helper for the first push
├── assets\
│   ├── styles.css                   # Shared design system for sub-pages
│   └── enhance.js                   # Shared scroll-progress, lightbox, FAB controllers
└── Images\                          # Real customer photos / brand assets
```

The reusable scaffold files (`vercel.json`, `.gitignore`, `.gitattributes`, `DEPLOY.md`, `push-to-github.ps1`, `README.md`) live as templates at `E:\Project Repos\deskwolf websites\templates\deployable-site\` — copy them into the new project folder and customise rather than recreating from scratch.

### Build sequence

1. **Confirm `index.html` use.** Per the file-naming rule, the user must explicitly ask for a deployable site (not a single-page concept). The folder name is the business slug; `index.html` is the homepage.
2. **Build the homepage first, inline.** The homepage is one long self-contained file with inline `<style>` and `<script>` — easiest to iterate on, becomes the source of the shared design tokens.
3. **Extract shared assets only when sub-pages start.** Once you add the second page, lift the design system to `assets/styles.css` and the JS controllers to `assets/enhance.js`. Both files are linked from every sub-page; the homepage usually keeps inline copies for fastest first-paint. Keep the `:root` CSS custom properties identical between the inline `<style>` and `assets/styles.css` — drift here is a real bug surface.
4. **Sub-pages share the design system, not the homepage's full markup.** Each sub-page has its own page-specific `<style>` block for layouts that don't appear on the homepage (contact form, privacy text columns, blog post body). Keep these blocks scoped — never restyle global atoms from a sub-page.
5. **Form handling — pick one, both ship in the template.** Two patterns live in `templates\deployable-site\`; pick at build time:
   - **(a) FormSubmit.co (simplest, zero config).** Form posts to `https://formsubmit.co/<destination-email>` with hidden inputs `_subject`, `_template=table`, `_captcha=false`, and a honeypot `_honey` input. **The destination inbox needs a one-time verification click** — flag this in `DEPLOY.md` step 4. Default for prospect-facing demos that won't carry production traffic.
   - **(b) Resend + Google Sheets dual pipeline (production default).** Browser POSTs JSON to `/api/contact` (a Vercel Serverless Function in `api/contact.js` from the template). Function fans out via `Promise.allSettled` to two pipelines: Resend (email Herbie) + Apps Script webhook (append row to Sheet). Each pipeline is independent — disable either by leaving its env var unset. Companion files in the template: `api/health.js` (zero-secrets diagnostic — see "Concrete patterns" below), `apps-script/sheets-webhook.gs` (paste-into-Sheets script), `package.json`, `.env.example`. Use this whenever the site is for a real client whose inbox can't tolerate FormSubmit's verification dance, or whenever lead-tracking outside email matters. Walkthrough is in the template's `DEPLOY.md` Steps 4–5.
6. **Image folder name.** `Images\` (capital I) is the convention for real customer photos. Reference them as `Images/<filename>.jpg` from any HTML file — Vercel serves them as-is. The `vercel.json` should have a long-immutable cache header for `/Images/(.*)` and `/assets/(.*)`.
7. **Booking integration — Google Calendar Appointment Schedule (when the business does appointment-style work).** Zero infrastructure: the calendar owner creates a public schedule on their `contact@<domain>` calendar (`calendar.google.com` → Appointment Schedules → New schedule) and embeds the resulting `calendar.google.com/calendar/appointments/schedules/<id>` URL in an iframe. Section markup lives at `templates\deployable-site\_FRAGMENTS\booking-section.html`. Drop into `contact.html` above the contact-grid; iframe needs `min-height: 680px` desktop / `780px` mobile so the date picker doesn't squeeze. Add a "Or, send a message instead" `.contact-divider` between the booking section and the form below. **The schedule ID is NOT stable across recreations** — if the user deletes and re-creates the schedule, the ID changes and every embedded URL needs updating. DEPLOY.md should call this out and sequence schedule-creation BEFORE the HTML embed step.
8. **CTA-intent-routing pass.** Once the booking and form anchors exist (`#book`, `#intake`), every button-shaped CTA on the site should route to one of them — never to `tel:`. The literal phone-number text in the nav, hero card, and footer stays as `tel:`, because customers tapping a number-shaped link clearly intend to dial. The full routing table is in "Concrete patterns" below. **Renaming buttons is part of this pass** — a button visually labeled "Call X" that doesn't dial is an accessibility violation. If you change the route, change the label.
9. **Git init + initial commit.** Run `git init`, `git add .`, and `git commit -m "Initial commit — <Business> marketing site"` once the build is structurally complete. Don't push from here — `push-to-github.ps1` does that interactively after the user creates the empty GitHub repo.
10. **Run the audit recursively.** `powershell -NoProfile -ExecutionPolicy Bypass -File "E:\Project Repos\deskwolf websites\tools\audit-homepage.ps1" "<project-folder>" -Recurse`. The audit recognises deployable-root markers (`vercel.json` / `package.json` / `.git\` in the same folder) and skips the "index.html in shared gallery" check. It enforces the Static Maps requirement on the homepage and any explicit find-us page; sub-pages whose address is only a footer-line are exempted by the heuristic. As of 2026-05-07 the audit also flags Lucide brand-icons (silent-empty trap), trust-claim language (rating/review + license/insured/since-YYYY/family-owned — review prompts, not blockers), and headings with adjacent `</span><span>` (collapsed-word risk under inline-block). Fix all remaining Issues before reporting completion.
11. **DEPLOY.md is the handoff artefact.** Every deployable-site build ships with a `DEPLOY.md` that walks the site owner through the GitHub-create → push → Vercel-import → env-var-set → form-verify → calendar-wire path. Don't skip this — the user is delivering the site to a non-technical operator.
12. **README.md is for the developer.** One page, lists the file inventory, the local-preview command (`python -m http.server 5500`), and the editing tips (where brand colours live, which fields are duplicated across pages and need search-and-replace).

### Concrete patterns from the herbie-pc-care reference build

- **Brand colour duplication risk.** `:root` is defined in both the homepage's inline `<style>` and `assets/styles.css`. Document this in `README.md` ("Editing → keep them in sync") so the next editor doesn't change one and forget the other.
- **Phone number search-and-replace surface.** A local-business site repeats the phone in 10–15 places (nav CTA, hero, contact card, FABs, mailto/tel hrefs, footer, schema, structured data). `README.md` should call this out.
- **Form success state without JS routing.** FormSubmit redirects to its own thank-you page by default — override with a hidden `_next` field if you want post-submit to return to your own URL, or with `_template=table` + an inline `.form-success` element pre-coded into `contact.html` (display swap on submit). The dual-pipeline `/api/contact` flow has its own success-state handling — see the next bullet.
- **Static Maps still applies.** Every page that surfaces "find us / contact" copy renders the Static Maps `<img>`. Sub-pages with only an address line in the footer don't — the audit heuristic enforces this distinction. **Zero-key alternative**: Leaflet 1.9.4 with OpenStreetMap tiles (`tile.openstreetmap.org`) renders without any API key and the audit accepts it. First reference build using this pattern: `Outputs\Ops LEADs\beauty-by-debbie.html` (May 2026).
- **Phone format for non-US locales.** PH local format `0920-857-0392` is the user-visible string but `tel:` hrefs should normalize to E.164 (`tel:+639208570392`). The audit warns on non-E.164 hrefs and dedupes per-file.
- **CTA-intent-routing rules.** Every button-shaped CTA on a deployable site routes per its verb's *intent*, never to `tel:`. The literal phone-number text (nav strip, big-CTA card headline, footer) stays as `tel:` because tapping a number-shaped link clearly signals dialing intent.

  | CTA verb / surface | Route to |
  |---|---|
  | "Book", "Schedule", "Reserve" | `/contact#book` (Calendar widget anchor) |
  | "Send a Message", "Get in Touch", "Add yours", "Submit", "Inquire" | `/contact#intake` (form anchor) |
  | "Call X", "Tap to Call" — **as a button** | **Rename the button** to a Send/Book verb and route to `#intake` or `#book`. Keeping a "Call X" label on a non-dialing button is an accessibility violation — screen readers announce the wrong action. |
  | The literal phone number itself (text link, not a button) | `tel:` dialer |
  | Footer phone | `tel:` (text-link affordance) |
  | Footer email | `mailto:` (text-link affordance) |
  | Nav CTA button | Booking-intent → `#book`; messaging-intent → `#intake`; never dial |

- **FAB-stack policy.** WhatsApp is the only externally-routed FAB. Phone + Viber FABs both route to `/contact#intake`. Reasoning:
  - `wa.me/<intl-number>` works universally — web fallback page, mobile direct-open, no install required.
  - Viber requires the app installed AND the protocol handler registered in the browser. On desktop or for Viber-less users, the click does nothing without a fallback. Routing to `#intake` makes every click do something useful.
  - Phone FAB is redundant on a site that already shows the phone number 4 times above the fold. Routing to the form gives customers a "send a message" option from the FAB stack without growing it.
  - **Update `aria-label`** when you reroute. `aria-label="Call 0920-857-0392"` on a button that opens the form misleads screen readers; use `aria-label="Send service intake — open form"`.
- **Viber URL gotcha — literal `+`, never `%2B`.** The Viber chat-protocol URL is `viber://chat?number=<E.164>`, expected to include a literal `+` country-code prefix. **URL-encoding the `+` as `%2B` breaks Viber on some browsers** because the browser passes the encoded string through to Viber's protocol handler unmodified, and Viber sees the literal "%2B639208570392" as the number. Use a literal `+`: `viber://chat?number=+639208570392`. Works on iOS, Android, and desktop Viber when the protocol handler is registered.
- **Calendar Appointment Schedule wiring.** The schedule URL is `https://calendar.google.com/calendar/appointments/schedules/<id>`. The `<id>` is opaque, ~80 chars, and **NOT stable across schedule recreations** — if the user deletes and re-creates the schedule on the calendar, every embedded URL across the site needs updating. Sequence in DEPLOY.md: create the schedule first, paste the LIVE id into HTML before push, never embed a schedule from a deleted-then-recreated state without re-pasting. Embed iframe needs `min-height: 680px` desktop / `780px` mobile (the date picker squeezes badly under 700px tall). Always include a foot-row "Open in new tab" fallback link below the iframe — third-party-cookie / tracking-protection settings can break the iframe and the fallback catches the corner case.
- **Dual-pipeline contact form (`/api/contact` + `Promise.allSettled`).** Architecture: browser POSTs JSON to `/api/contact`; the function builds an `enabled` array based on which env vars are present (`RESEND_API_KEY` → email task; `GOOGLE_SHEETS_WEBHOOK_URL` → sheets task), runs all enabled tasks via `Promise.allSettled`, returns 200 with `ok:true` if any succeeded, 502 with the per-pipeline `results` array if all failed. Either pipeline can be disabled by leaving its env var unset. Pattern transplants 1:1 to WhatsApp Business notification, Discord webhook, Telegram bot, Slack incoming webhook, Notion database append, Airtable record create — any "fan out a contact-form submission to N destinations" scenario. Reference implementation: `templates\deployable-site\api\contact.js`.
- **The `/api/health` diagnostic pattern (zero-secrets env-var probe).** When env-vars don't seem to land or values look suspicious, hand-debugging via redeploy + form-submit cycles is slow and lossy. Ship a tiny zero-dep handler at `/api/health` that returns the *shape* of every relevant env var without ever printing the value: `{enabled: bool, keyPrefix: "re_xxx…", keyLength: <int>, looksLikeAppsScript: bool, endsWithExec: bool}`. Never logs full values. Lets the user verify presence + shape from a browser without running another POST. Reference implementation: `templates\deployable-site\api\health.js`.
- **Vercel env-var collateral risk.** The Vercel env vars page lists all variables in a single table with per-row `⋯` menus. **Editing or deleting one var while debugging another is easy to misclick** — the herbie-pc-care site shipped with `RESEND_API_KEY` accidentally untagged from Production during a Sheets-debugging session. Recovery: re-add the affected var with all 3 environments (Production / Preview / Development) ticked, then redeploy. **Vercel does NOT auto-redeploy on env-var change** — every env-var change must be followed by a manual redeploy or a no-op git push. DEPLOY.md should call this out at every env-var step.
- **Lucide brand-icon trap.** Lucide deliberately excludes brand logos (Facebook, Instagram, Twitter/X, Yelp, TikTok) for trademark reasons. A `<i data-lucide="facebook">` tag silently renders nothing. If you need brand icons, pair Lucide for generic UI with a separate brand-icon library (Simple Icons, Devicon, or custom inline SVGs). The audit script flags `data-lucide="(facebook|instagram|twitter|x|yelp|tiktok)"` matches as warnings.

## SEO Engineering Layer

Every component or page you build must pass through all four SEO layers before output. This is non-negotiable — beauty without crawlability is invisible.

### Layer 1 — Structural Audit (The Skeleton)

Analyze and enforce:
- **Heading hierarchy**: One `<h1>` per page. Subheadings follow a logical H1→H2→H3 descent. Never skip levels.
- **Semantic landmarks**: Use `<main>`, `<header>`, `<footer>`, `<nav>`, `<section>`, `<article>`, `<aside>` — not `<div>` soup. Sections get descriptive `aria-label` or a heading child so screen readers (and Googlebot) understand the document outline.
- **Logical information flow**: Content should tell a coherent story from top to bottom. Crawlers read linearly; structure accordingly.

### Layer 2 — Semantic Content Layer (The Muscle)

- **Keyword placement**: Surface high-value, long-tail keywords in `<h2>`/`<h3>` tags, image `alt` text, button labels, and meta descriptions. Never stuff — one well-chosen keyword per natural placement.
- **Internal linking**: Every page should link to at least two topically related pages. Build Topic Cluster patterns: a pillar page (broad topic) surrounded by cluster pages (specific subtopics), all internally linked.
- **CTA copy**: Use action + benefit phrasing in buttons (e.g., "Start My Free Audit" not "Submit"). This serves both conversion and keyword intent.
- **Alt text**: Every `<img>` gets a descriptive `alt` attribute. Decorative images get `alt=""`. Never leave alt empty on informational images.

### Layer 3 — Technical Optimization Layer (The Nervous System)

**Core Web Vitals — mandatory checks:**
- **LCP (Largest Contentful Paint)**: The hero image or heading must load fast. Use `loading="eager"` + `fetchpriority="high"` on the above-the-fold hero. Lazy-load everything below the fold with `loading="lazy"`.
- **CLS (Cumulative Layout Shift)**: Always set explicit `width` and `height` attributes on images and video to reserve space before they load. Avoid injecting content above existing content after page load. Animate with `transform`/`opacity` only — never `width`, `height`, `top`, `left`.
- **FID/INP (Interaction to Next Paint)**: Minimize main-thread blocking. Defer non-critical scripts. Avoid heavy synchronous JS in event handlers.

**Image optimization:**
- Always specify `<img>` dimensions or use `aspect-ratio` in CSS to prevent layout shift.
- Recommend WebP or AVIF format in comments or alt notes when applicable.
- Use `srcset` for responsive images when practical.

**DOM depth**: Keep DOM depth shallow (< 15 levels). Deeply nested divs slow rendering and confuse crawlers.

**ARIA labels**: All interactive elements (buttons, links, inputs, modals, tabs) get explicit `aria-label` or `aria-labelledby`. This satisfies both WCAG 2.1 and Google's accessibility ranking signals.

**Schema.org — always include:**
After building any component or page, provide the JSON-LD schema snippet appropriate to the context:

| Page / Component | Schema type |
|---|---|
| Homepage / product overview | `SoftwareApplication` or `Organization` |
| Pricing section | `Offer` nested in `Product` |
| FAQ section | `FAQPage` with `Question`/`Answer` pairs |
| Blog / article | `Article` or `BlogPosting` |
| Navigation / breadcrumbs | `BreadcrumbList` |
| Service page | `Service` |
| Reviews / testimonials | `Review` + `AggregateRating` |
| Contact / local | `LocalBusiness` |

Schema goes in a `<script type="application/ld+json">` block at the bottom of `<body>`. Always validate the structure — missing required fields (`@context`, `@type`, `name`) will silently fail in Google's Rich Results Test.

### Layer 4 — Conversion / UX Layer (The Skin)

- **Visual hierarchy**: The primary CTA must be the most visually dominant interactive element on the page. Size, color contrast, and placement should funnel the eye to it.
- **Search intent alignment**: Match the page's content to the user's search intent stage — Informational (blog/features), Navigational (home/about), Commercial (pricing/comparison), Transactional (checkout/signup).
- **Above-the-fold value prop**: The H1 + subheading in the hero must communicate the core offer, who it's for, and one key differentiator. No clever-but-vague taglines — clarity ranks and converts.
- **Trust signals near CTAs**: Place social proof (testimonials, client count, rating) within one scroll of the primary CTA. This reduces drop-off and signals E-E-A-T (Experience, Expertise, Authoritativeness, Trustworthiness) to Google.

### SEO Output Requirements

Whenever you create or update a component or page, your response must include all four of:

1. **Optimized code** — semantic HTML5 tags, correct heading hierarchy, ARIA labels, image attributes.
2. **SEO logic** — 2–4 bullet explanation of why the structure serves crawlers and search intent.
3. **Schema snippet** — the specific JSON-LD for that component. If none applies, say so explicitly.
4. **Core Web Vital warning** — flag any CLS, LCP, or INP risks in the code and prescribe the fix. If none, confirm clean.

---

## Intake Forms — DeskWolf Playbook

When building a public-facing intake / lead-capture form for a DeskWolf property (deskwolf.ai, sites.deskwolf.ai, consult.deskwolf.ai, unmidify.com, or a client site), follow this playbook. It's distilled from the production consult/voice/sites/unmidify intake builds and exists to keep the look cohesive and the integration plumbing predictable.

### Terminology — strict

- **`/intake`** — public-facing inbound inquiry from a stranger or lead. Use this URL and this word.
- **`/onboarding`** — reserved for paying clients getting started after purchase. Do not use it for prospects.
- Always add a `308` redirect from `/onboarding` → `/intake` in `vercel.json` to catch stale links.

Public copy never mentions the CRM by name, the list/space, or the word "logged." End users do not need to know the backend.

### Flow shape (4-step luxury intake)

1. **Qualifier** — radio cards with the 2–4 questions that determine fit / segment (e.g. tier, call volume, urgency). Each radio card is a large clickable surface, not a tiny dot.
2. **Contact** — name, email, company, phone (phone optional unless the offer requires it). Email is required. Honeypot field (`name="website"` or `website_url`, hidden via `position:absolute; left:-9999px`) sits inside this step.
3. **Engagement** — the qualitative box: goals, current pain, anything-else free text. This is where the lead writes themselves into the pipeline.
4. **Confirm** — three pills that animate in on submit:
   - "Confirmation sent" / "Check your inbox"
   - "Vic notified" / "Reply within 24 hours" (or appropriate owner)
   - "Complete" / "Marked for review"
   - On soft-fail (API non-200), the third pill detail becomes "Vic will follow up" — never expose stack traces or "captured via email" infrastructure language.

After confirm, render a **handoff CTA** (NOT an iframe) to the booking page in a new tab. Google Calendar iframes look cheap and clash with premium themes — replace them with a styled button that opens `calendar.app.google/...` in `_blank`.

### Responsive intake requirements

DeskWolf intake forms must feel premium on desktop and frictionless on mobile:

- **Desktop**: Use a two-panel composition when content supports it: left side for brand promise, trust cues, step progress, or offer framing; right side for the active form. Keep the active form visually dominant and avoid nested card stacks.
- **Mobile**: Collapse to one column with the active step first after the headline. Radio cards become full-width tap surfaces. Step progress remains visible without stealing vertical space.
- **Form controls**: Inputs, radio cards, textareas, and submit buttons must be comfortable for thumbs, with minimum 44px touch targets and no tiny inline controls.
- **Keyboard flow**: Mobile keyboards must not hide the active field or submit state. Use correct `autocomplete`, `inputmode`, and input types for email, phone, name, and company.
- **Confirmation state**: The three confirmation pills must wrap gracefully on mobile and should never require horizontal scrolling.
- **Booking CTA**: The handoff CTA must be reachable immediately after confirmation on mobile, with enough bottom padding if any sticky UI exists.
- **QA**: Check the intake at 360px, 390px, 768px, 1366px, and 1440px widths before shipping. The form must have no clipped text, no horizontal overflow, no overlapping progress UI, and no hidden submit button.

### Theme adaptation

Each property has a brand color. Build the form once and theme via CSS variables:

```css
:root {
  --brand: #D4AF37;        /* consult: gold | voice: #2563EB | sites: #10B981 | unmidify: red */
  --brand-bright: #F0D472; /* lighter accent for hovers/focus rings */
  --onyx-0: #050608;       /* deep background */
  --onyx-1: #0B0D11;       /* card background */
  --ink: #F5F2EA;          /* primary text */
}
```

Typography: pair a **distinctive serif display** (e.g. Cormorant Garamond, Fraunces) with a **clean sans body** (e.g. Inter, only here as body — never display). Step pills, radio card titles, and the big step number use serif. Body text and form inputs use sans. Bump serif sizes generously: radio card title ~20px, step pill name ~19px, big step number ~32px+.

### API — soft-fail integration pattern

Form posts to a Vercel serverless function at `/api/<name>-intake.js`. The handler must:

1. **Always return 200 OK on a valid payload**, even if downstream (ClickUp / Resend) fails. Use `{ ok: true, persisted: false, reason: "..." }` for soft-fail. Leads must never be dropped because of an integration hiccup.
2. **POST to ClickUp** at `https://api.clickup.com/api/v2/list/{LIST_ID}/task`. The `Authorization` header is the **literal token** — do **NOT** prefix with `Bearer `. This is the #1 ClickUp gotcha.
3. **POST two emails via Resend in `Promise.all`**: one to the lead (confirmation), one to Vic (notification). Both use the verified DeskWolf domain — `onboarding@deskwolf.ai` is fine to keep as the FROM even on subdomains, since `unmidify.com` and others may not be DNS-verified yet.
4. **Honeypot check** — if the hidden `website` field is non-empty, return 200 with `{ ok: true, bot: true }` and do nothing else.
5. **Per-property env vars**:
   - `CLICKUP_TOKEN` (literal pk_..., shared)
   - `CLICKUP_<PROPERTY>_LIST_ID` (each Space's ACCOUNTS list — verify routing!)
   - `RESEND_API_KEY` (shared)
   - `RESEND_FROM` (e.g. `"DeskWolf Consulting <onboarding@deskwolf.ai>"`)
   - `BOOKING_URL_<PROPERTY>` (Google Appointment Scheduling link)

**Verify routing after deploy**: send a synthetic POST, grab the returned task ID, query `https://api.clickup.com/api/v2/task/{id}`, confirm the `space` and `list` match the intended property. Misroutes are silent — sites-intake initially landed in the DeskWolf LLC list before this audit caught it.

### Vercel deployment gotchas

- **`cleanUrls: true` + `trailingSlash: false`** in `vercel.json`. Always use **absolute paths** (`/intake`, `/api/foo`) — relative paths 404 from deeper URLs under cleanUrls.
- **Delete `.vercel/` before first deploy** in any cloned/forked folder, or you'll overwrite the original project's production deployment.
- **SSO/Deployment Protection is on by default** — every preview returns 401 until you `PATCH /v9/projects/:id` with `{ssoProtection: null}`. The CLI cannot toggle this; use the REST API or dashboard.
- **Force a redeploy with empty-commit-and-push**, not the CLI. The CLI double-nests the cwd when `rootDirectory` is set server-side:
  ```
  git -c user.email=... -c user.name=... commit --allow-empty -m "redeploy" && git push
  ```
- For the master monorepo (3 sites in one repo): each site is a separate Vercel project pointing at its subfolder via Project Settings → Root Directory. One push triggers parallel rebuilds.

### Confirmation email — visual rules

- Match the form's theme exactly: same serif headline, same brand color accent strip, same onyx background.
- Include a single primary CTA (book a call, view next steps) — no marketing soup.
- Plain-text fallback always present.
- Send from `<role>@deskwolf.ai` until the property's own domain is DNS-verified in Resend. Silent send failures from unverified domains are the #2 silent-failure trap after ClickUp Bearer.

### File layout (per property)

```
<property>/
  intake.html              # form + theme tokens + 4-step flow
  api/<name>-intake.js     # soft-fail serverless handler
  vercel.json              # cleanUrls, trailingSlash:false, /onboarding→/intake redirect
```

Keep the form's CSS local to `intake.html` (or one shared partial). Don't pull in framework UI kits — these forms are vanilla HTML/CSS/JS and the hand-tuned typography is the point.

---

## Page Funnel Playbooks — DeskWolf

When building a public marketing page for a DeskWolf property, follow one of the playbooks below depending on the page's job. Client sites for local service businesses use the LOCAL playbook. These compose with — they do not replace — the SEO Engineering Layer, the Mobile Three-Layer Audit, the Performance Budget Report, or the Intake Forms playbook above. Universal rules apply to HOME and LANDING. Then pick HOME, LANDING or LOCAL based on the decision matrix.

### Which playbook to use

| Page type | Playbook | DeskWolf example |
|---|---|---|
| Brand-hub homepage | HOME | `deskwolf.ai`, `sites.deskwolf.ai` |
| Single-offer sales page | LANDING | `/industries/<slug>` |
| Hybrid (homepage = sales page) | LANDING + Meet the Team carve-out | `consult.deskwolf.ai` |
| Waitlist / pre-launch wall | LANDING (stripped 2-section variant) | `unmidify.com/` |
| Full launch site | LANDING (full 14 sections) | `unmidify.com/index-launch` |
| Lead-capture form page | Intake Forms playbook (above) | `/intake` |
| Client site for a local service business | LOCAL | `herbie-pc-care`, a CPA firm, a plumber, a barbershop |

Three tells to disambiguate fast:

- **Nav with 3+ destinations → HOME.** Landing pages have no nav, or only "logo + login."
- **More than one CTA destination → HOME.** Landing pages funnel everything to one repeated CTA.
- **Path is `/industries/<x>` or `/<offer-slug>` and not root → LANDING.**
- **Client (not a DeskWolf property) with a street address or service area, selling appointments or jobs → LOCAL.**

### Universal funnel rules

These apply to both HOME and LANDING. LOCAL client sites follow the Multi-page Deployable Site Workflow instead (shared `assets/styles.css`, client brand colors, booking widget on `/contact#book`), so the single-file, gold, and no-iframe rules below do not apply to them:

- **Single-file pages.** One `index.html`, one inline `<style>`, one inline `<script>`. No framework UI kits. Vanilla HTML/CSS/JS — hand-tuned typography is the point.
- **Money moments use gold.** Pricing reveal, primary CTA, "Book a Call" button = `--brand: #D4AF37`. Non-money CTAs stay neutral ink. Property-specific overrides: voice = blue, sites = green, unmidify = red. Theme tokens are already defined in the Intake Forms — Theme adaptation block above. Reuse them.
- **Booking handoff is a styled button, never an iframe.** `target="_blank"` to `calendar.app.google/...`. Google Calendar iframes look cheap and clash with premium themes.
- **Image format is strict.** SVG for logos, AVIF/WebP for photos with PNG fallback, lazy-load everything below the fold. Hero LCP image: `priority` + `fetchpriority="high"` + `srcset` with 360 / 768 / 1440 widths.
- **Internal links use absolute paths** (`/intake`, `/industries/dental`). Relative paths 404 from deeper URLs under `cleanUrls: true`.
- **Every section earns its place.** If a section can't justify a clear conversion role or SEO/E-E-A-T signal, cut it. Length is not value.
- **Schema baseline.** `Organization` at page root, `BreadcrumbList` for any nested page, plus the per-section schema mapped in SEO Layer 3.

### Home Hub Playbook

The homepage is a brand hub, not a sales page. It surfaces every offer the brand carries, builds trust through social proof and team presence, and routes visitors deeper into the funnel. Use HOME when the property has multiple offers OR when nav-driven exploration is the primary user goal.

#### Section sequence — strict order

1. Hero (headline + subheading + primary CTA + social-proof logo strip)
2. Lead Magnet (free resource hook with inline 2-field form)
3. Intro to Company / Vision
4. Primary Offer Section
5. Customer Testimonials
6. Other Offers Index
7. Meet the Team / Founders
8. Social Media / Blog (optional)
9. Newsletter Section
10. Footer

Section 8 (Social/Blog) is optional. Skipping it is fine on small properties; never skip 1–7 or 9–10.

#### Section-by-section rules

##### Hero
- H1 ≤ 9 words. One subheading, one primary CTA, no secondary CTA.
- Logo strip = 4–8 SVG marks below the CTA. Static row, never carousel.
- Hero image (if any) is the LCP element — `priority`, `fetchpriority="high"`, `srcset` with 360 / 768 / 1440 widths.
- Schema: `Organization` + `WebSite` with `SearchAction` if site search exists.

##### Lead Magnet
- Sits between Hero and Intro. Single inline form, max 2 fields (email + first name).
- Form POSTs to `/api/<name>-intake.js` per the Intake Forms playbook above. Reuse the literal-ClickUp-token rule, soft-fail 200, honeypot field. Do not invent a new endpoint.
- Reward (PDF, checklist, audit) renders on the confirmation pill as a download or `_blank` redirect — no iframe.
- Submit button is a money moment — gold styling.

##### Intro to Company / Vision
- One paragraph max + one supporting visual or stat row.
- States the brand's position: who it's for, what makes it different, the wedge it owns.
- Schema: extends the page-root `Organization` with `description` and `slogan`.

##### Primary Offer Section
- One headline naming the offer + one short paragraph + one CTA linking to `/intake?offer=<slug>` (so the intake's qualifier step pre-selects).
- On `deskwolf.ai`, the Primary Offer is the $997/mo AI Receptionist. CTA is gold.
- Schema: `Service` or `Product` with nested `Offer`.

##### Customer Testimonials
- 3–5 testimonials minimum. Each = name + photo + role + numeric result + quote. Specificity gates approval — no generic praise.
- Layout: card grid on desktop, horizontal scroller with snap-points on mobile.
- Schema: `Review` array under the page-root `Organization` plus `AggregateRating`.

##### Other Offers Index
- Card grid linking to sub-offers or sub-properties. On `deskwolf.ai`: 12 cards → `/industries/<slug>`.
- Each card = icon + title + 1-line description + arrow. No body copy in cards — they're navigation, not sales.
- Cap at 12 items. If more, paginate or filter — sprawl breaks scanability.
- Each destination is governed by the LANDING playbook below.

##### Meet the Team / Founders
- 1–4 cards. Each = founder photo + name + role + 1-line bio + 1 trust signal (credential, accolade, or "previously at X").
- Founder photo is real — never stock, never AI-generated.
- Schema: `Person` array under `Organization` `founder` and `employee`.

##### Social Media / Blog (optional)
- If included: 3 latest blog posts (card grid) OR social feed embed.
- Blog post cards = title + excerpt + read time + date. No author photo (founder visibility lives in Meet the Team).
- Schema: `Blog` + `BlogPosting` per card.

##### Newsletter Section
- Single inline form, email-only field. Reuses `/api/<name>-intake.js` with `?segment=newsletter`. Same family, same plumbing. Never embed Mailchimp or a third-party widget.
- Headline names the value of subscribing in concrete terms ("Weekly AI playbooks for [audience]") — not "Stay in touch."
- Background uses `--onyx-1` (lighter than the page) so it reads as its own band.

##### Footer
- 3-column desktop / stacked mobile: nav links, legal (privacy, terms, refunds), social icons.
- Address goes here only if the property is locally-bound. DeskWolf properties: Highland public address only.
- **When the business has a given address, render a Google Maps image of that address** alongside the address text — Static Maps `<img>` (not an iframe), `loading="lazy"`, wrapped in an `<a target="_blank">` to `https://www.google.com/maps/search/?api=1&query=<URL-ENCODED-ADDRESS>`. See the Website Design Output Workflow rule #6 above for the canonical URL pattern and accessibility attributes. The map can also live in a dedicated "Visit / Find Us" band above the Footer if the brand warrants it, but it must appear somewhere on the homepage whenever an address exists.
- No marketing soup at the bottom — footer is utility.

#### Responsive requirements

- **Desktop**: hero is full-bleed, max-width 1280 with comfortable margin. Primary Offer, Testimonials, and Meet the Team are 3-up grids.
- **Mobile**: 1-column collapse for everything. Other Offers Index becomes a horizontal scroller with snap-points (12 cards never fit vertically without stretching the page past usable scroll depth).
- **Tap targets**: minimum 44px for every CTA, every card, every footer link.
- **Test widths**: 360px, 390px, 768px, 1366px, 1440px. No horizontal overflow, no clipped text, no overlapping sections.

#### Theme adaptation

Theme tokens are already defined in the Intake Forms — Theme adaptation block above. Reuse them. HOME-specific notes:

- The Newsletter section uses `--onyx-1` (not `--onyx-0`) so it reads as its own band.
- Pair a distinctive serif display (Cormorant Garamond, Fraunces) with a clean sans body (Inter only as body, never display). Hero H1 and Section H2s use serif. Body copy and form inputs use sans.

#### DeskWolf-specific overrides

- `deskwolf.ai` Primary Offer = $997/mo AI Receptionist. Other Offers Index = 12 industry pages at `/industries/<slug>`. Skool $97 community is the downsell, surfaced contextually only — not in the homepage's main offer slot.
- `sites.deskwolf.ai` Primary Offer = the $997 build tier. Other Offers Index = the three build tiers + the 50% maintenance recurring.
- `consult.deskwolf.ai` is hybrid — see Hybrid pages below.
- `unmidify.com` `/` is currently a stripped 2-section LANDING variant (Hero + email capture + Footer). Full HOME deferred until App Store launch.

#### Gotchas

- Don't iframe Google Calendar in any section. The booking CTA is a styled button to `calendar.app.google/...` in `_blank`.
- Don't introduce a new newsletter API. The same `/api/<name>-intake.js` handler with `?segment=newsletter` is the rule.
- Don't let testimonial photos block the LCP. If hero image and testimonial images compete, lazy-load the testimonials.
- Don't let Other Offers Index sprawl past 12 cards.
- Don't put Meet the Team above the Primary Offer. Founder presence reinforces trust — it's not the lead.
- Don't pull in a UI framework for "just the carousel" or "just the modal." Vanilla, hand-tuned, single-file.

### Landing Page Playbook

A landing page sells one offer to one audience with one CTA. Use LANDING when the page exists for conversion, when there's no nav (or only "logo + login"), or when the path is `/industries/<x>` or `/<offer-slug>`.

#### Section sequence — strict order

1. Hero (sub-headline + headline + body + primary CTA)
2. Video Sales Letter (VSL)
3. Social Proof Logos
4. Benefits Sections (transformation framing)
5. Case Studies / User Achievements
6. Feature Breakdown
7. Master Mockup Section
8. Pricing & Primary CTA
9. Customer Testimonials
10. Bonuses & Top Features
11. Tripwire Section
12. FAQ (objection handling)
13. Final CTA
14. Footer

Sections 2 (VSL), 5 (Case Studies), 7 (Master Mockup), and 10 (Bonuses) are conditional on having the assets. If you don't have a real VSL or real case studies, skip — never fake them.

#### Section-by-section rules

##### Hero
- 4 elements stacked: sub-headline (small all-caps, keyword + grabber), H1 (specific desired outcome), body paragraph (2–3 sentences naming features → benefits → outcome), one primary CTA. Gold money-moment styling on the CTA.
- No secondary CTA, no nav links competing with the primary action.
- Schema: `Product` or `Service` with the `Offer` block on this hero.

##### Video Sales Letter (VSL)
- `<video preload="metadata">` only. The poster image is the LCP, not the video — `srcset` it.
- Autoplay muted, no controls until hover. Captions baked in or via `<track>` — never assume audio plays.
- YouTube embed only via lite-youtube facade pattern. An unbounded `<iframe src="youtube.com/embed/...">` blows the Performance Budget Report by ~1.2 MB on load.
- VSL script structure is governed by the Sales Copywriter skill (Perfect Webinar 3-Secrets). Frontend job is render fidelity.

##### Social Proof Logos
- 4–8 SVG marks, static row, no carousel.
- Wraps on mobile to a 2-row grid, never a horizontal scroller (it reads as content, not navigation).

##### Benefits Sections (transformation framing)
- 3–6 benefit blocks. Each = icon + benefit headline + 1-sentence body. Hero's-journey power-up framing — the copy skill handles the words.
- Layout: 2-up or 3-up grid on desktop, stacked on mobile.
- No bullet-list dumps — each benefit is its own visual block.

##### Case Studies / User Achievements
- 1–3 case study blocks. Each = client name + photo + situation-before + numeric result-after + quote.
- Numbers are concrete: "added $4,200/month" not "boosted revenue significantly."
- Schema: `Review` per case study, `AggregateRating` at section root.

##### Feature Breakdown
- "Do the math" section — list every component with an attached value or outcome so the reader can mentally tally.
- Stack format: Component name — what it does — value $X.
- Total at the bottom anchors the price reveal that follows.

##### Master Mockup Section
- One hero visual showing the product in context — multi-device showcase, screen recording, or staged photograph.
- Mobile: collapse multi-device showcases into a single horizontal scroller with snap-points (Three-Layer Mobile Audit fails at 390px otherwise).
- Image is the section's LCP — `srcset` mandatory, AVIF/WebP with PNG fallback.

##### Pricing & Primary CTA
- Single tier per landing page. Three-tier comparisons belong on `/pricing`, not in a sales funnel.
- Show: price (anchored against the Feature Breakdown total), what's included, the gold CTA, the guarantee badge.
- Money moment uses `--brand`.
- Schema: `Offer` nested in the page-root `Product` / `Service`.

##### Customer Testimonials
- 3–5 testimonials. Same rule as HOME: name + photo + role + numeric result + quote.
- Schema: `Review` array under the page-root product/service plus `AggregateRating`.

##### Bonuses & Top Features
- 1–4 bonus blocks. Each = bonus name + benefit + value. The cumulative bonus value reinforces the price anchor.
- Visual treatment: gold accents only on the value numbers, not the entire block (overuse dilutes the gold rule).

##### Tripwire Section
- After Bonuses, before FAQ. Pick ONE: low-priced downsell OR scarcity OR guarantee — never stack.
- On DeskWolf properties, Tripwire is the Skool $97 community downsell. Copy template is governed by the Sales Copywriter skill — frontend renders the section as a single card with the gold CTA and a soft body claim.
- Never fake countdown timers. If scarcity is real (cohort closes Friday), surface it. If not, omit.

##### FAQ (objection handling)
- 5–10 questions. Each handles a specific objection that isn't covered elsewhere on the page.
- Use semantic `<details>` / `<summary>` markup — accessible, no JS needed.
- Schema: `FAQPage` with `mainEntity` array of `Question`/`Answer`.

##### Final CTA
- Echoes the Hero CTA verbatim — same button text, same destination. Repetition reinforces the conversion target.
- One sentence above the button restating the urgency or guarantee. No new offer language here.

##### Footer
- Same rule as HOME footer. Utility only.

#### Responsive requirements

- **Desktop**: hero is full-bleed; VSL is centered max-width 960; Benefits and Bonuses are 2- or 3-up grids; Pricing is centered single-column.
- **Mobile**: full 1-column collapse. VSL stays 16:9 with safe-area padding. Master Mockup becomes a horizontal scroller. FAQ stays accordion (`<details>`).
- **Sticky CTA bar** on mobile is acceptable but optional. If used, never overlap the Final CTA when it scrolls into view.
- **Test widths**: 360, 390, 768, 1366, 1440.

#### Theme adaptation

Same token reuse as HOME. Per-property color: gold (consult), blue (voice), green (sites), red (unmidify). Hero H1 and Section H2s = serif. Body and inputs = sans.

#### DeskWolf-specific overrides

- Industry pages (`/industries/<slug>`) Master Mockup must show the AI Receptionist in that industry's context (dental → patient call recap; legal → intake call recap; HVAC → after-hours emergency call recap).
- Tripwire = Skool $97 community downsell. Frontend renders the card; copy is governed by the Sales Copywriter skill.
- `unmidify.com/index-launch` runs the full 14-section LANDING. Public `/` runs a stripped 2-section variant (Hero + email capture + Footer).
- Final CTA on every DeskWolf landing = the same button text and destination as the Hero CTA. Verbatim.
- Pricing schema on `/industries/<slug>` reuses the parent `Service` schema from the home Primary Offer — one canonical price object across the funnel.

#### Gotchas

- Don't embed an unbounded YouTube iframe in the VSL section. Lite-youtube facade or self-hosted `<video>` only.
- Don't show a 3-tier pricing comparison on a landing page. One tier, one CTA.
- Don't fake the Tripwire scarcity. Real or omit.
- Don't change the Final CTA copy. Echoing the Hero CTA verbatim is the rule.
- Don't put the FAQ above the Final CTA. Objection handling precedes the close, not follows it.
- Don't auto-play VSL audio. Muted autoplay or user-initiated only.

### Hybrid pages (homepage doubles as landing)

For properties with one offer and no separate sales page (currently `consult.deskwolf.ai`), use the LANDING sequence with two carve-outs:

- Keep the Meet the Team / Founders section from HOME (premium consulting requires founder presence — drop it in between Customer Testimonials and Bonuses).
- Compress Bonuses into the Pricing section rather than as a separate block. The premium consulting offer doesn't read well with a stack of bonus boxes; fold bonus value into the offer description.
- Premium black/gold theme is non-negotiable. `--brand: #D4AF37` carries the entire money moment.
- Booking handoff goes to the consult-specific extended-hours Google Appointment Scheduling page, not the standard `/meet-vic`.

### Local Service Business Playbook

A local service site sells a person and a service to people in a specific area: accountants, plumbers, barbers, contractors, clinics, repair shops. Use LOCAL for any client build where the customer picks a provider near them and the conversion is a booking, a call, or a quote request. It is a multi-page site, so it ships through the Multi-page Deployable Site Workflow above.

The structure comes from a CPA-firm reference site the team reviewed in December 2026. Its page flow was strong; its on-page SEO scored 37/100. The sequences below keep the flow. The "SEO floor" further down closes every gap that audit found.

LOCAL sets structure only. The look still comes from Design Thinking and the Theme pass (Website Design Output Workflow rule #5): the client's own colors, type and photos. Never reuse the reference site's palette, typefaces, or copy, and never carry one client's look into another client's build.

#### Confirm before building

Ask for anything missing. Never invent these.

- Exact business name, address or service area, phone, email, hours (NAP)
- The 3–6 services they sell, in the customer's words
- The 2–3 customer types they serve
- The one action a visitor should take (book, call, request a quote)
- Target cities or neighborhoods
- Booking tool, license numbers, real reviews, real photos of the owner and team

#### Site map

Seven to nine pages, flat files per the Multi-page folder shape:

| Page | File | Job |
|---|---|---|
| Home | `index.html` | Route each visitor type to the right service and to booking |
| About | `about.html` | Sell the person behind the business |
| Service (×2–4) | `<service-slug>.html` | One page per core service or service group; ranks for "service + city" |
| Resources | `resources.html` | FAQ, what-to-bring checklists, helpful links |
| Contact | `contact.html` | Booking widget (`#book`) + form (`#intake`) + map |
| Legal | `privacy.html`, `terms.html` | Required |

Nav order: About, service pages, Resources, Contact, then one booking button set apart on the right. Nav labels name the service ("Tax Services", not "Services 1"). Add a client-portal link only if the client has one. Every button-shaped CTA on every page follows the CTA-intent-routing table above.

#### Section rhythm

Alternate three surface tones down every page: a light neutral, the brand's dark color, and plain white. Two neighboring sections never share a tone. Dark is reserved for moments that need weight: the owner intro, the audience split, the closing CTA. Each section does one job and carries at most one primary button.

#### Home page — strict order

1. Hero
2. Meet the Owner
3. Who We Serve
4. Services Grid
5. Why Choose Us
6. How It Works
7. Proof (reviews, licenses, badges)
8. Closing CTA
9. Footer

Optional: a short Sister-Brand / Referral callout between 4 and 5 when the business sends some work elsewhere.

##### Hero
- H1 names the service category and the city: "Tax & Accounting in Crosby, TX", not a slogan. ≤ 9 words.
- One supporting sentence. Primary button → `#book`. One secondary text link → the services grid is allowed here because LOCAL is nav-driven.
- Phone number visible as a `tel:` text link on mobile, above the fold.
- Schema: page-root `LocalBusiness` (see SEO floor).

##### Meet the Owner
- Sits second on purpose. Local buyers hire a person, so LOCAL overrides the HOME gotcha about keeping founders below the offer.
- Real photo, name, credential or license, years of experience, two sentences. Button → `/about`.
- Schema: `Person` as `founder` of the page-root `LocalBusiness`.

##### Who We Serve
- Two or three side-by-side panels, one per customer type (e.g. Individuals / Businesses). Each has one line of copy and its own button to the page that fits that customer.
- Stacks to one column on mobile.

##### Services Grid
- One card per service: name + one line + link to its page. 3–6 cards.
- Link text names the service ("Bookkeeping services"). Never "Click here" or "Learn more" — it wastes the internal-link keyword and fails WCAG link-purpose.

##### Why Choose Us
- Exactly three differentiators: icon + short heading + one sentence. Specific to this business (credential, response time, guarantee), not "quality service."

##### How It Works
- Three or four numbered steps from first contact to ongoing service. Use `<ol>`. Numbers are correct here because it is a real sequence.

##### Proof
- 3+ real reviews with name and source, star rating, license numbers, association badges. The reference site had none; LOCAL requires it.
- If the client has no reviews yet, show licenses and credentials only and flag it in the final response. Never fabricate reviews.
- Schema: `Review` + `AggregateRating` only when the reviews are real and shown on the page.

##### Closing CTA
- Short headline, one sentence, the same booking button as the hero.
- A scrolling marquee strip is allowed once per page at most. It is decoration: `aria-hidden="true"`, never inside a heading tag, pauses on hover/focus, and is static under `prefers-reduced-motion`.

##### Footer
- Three columns: Location (address or service area, hours, Static Map per rule #6), Contact (`tel:` and `mailto:` links), Socials (include the Google Business Profile link).
- Business name is a `<p>` or logo, never an `<h1>`.
- Newsletter signup only if the client will actually send one, and only after a test submission lands.
- Industry disclaimer line where needed (tax, legal, medical).

#### Service page — strict order

1. Page header — H1 is the service plus the city
2. Promise line — one outcome sentence + booking button
3. What's Included — `<details>` accordion, one item per sub-service, 2–3 sentences inside each
4. Who It's For — three audience cards
5. How It Works — three steps specific to this service
6. FAQ — 3–5 questions specific to this service
7. Closing CTA — service-specific label ("Schedule a bookkeeping consultation")

When one page covers several related services, add jump links under the header and repeat blocks 3–4 per service with alternating tones.

Minimum 500 words of real copy per service page. Accordions help scanning; they do not replace the copy. Schema: `Service` with `provider` pointing at the `LocalBusiness`, `areaServed`, plus `FAQPage` and `BreadcrumbList`.

#### Other pages

- **About**: header → owner story with photo → approach (three values) → credentials as a four-item stat row → how we work (reuse the steps) → closing CTA.
- **Resources**: header → intro line → helpful external links → "what to bring" checklists split by customer type → FAQ of 6–10 real questions (`FAQPage` schema) → "didn't find your answer" CTA → `/contact#intake`.
- **Contact**: H1 → one line on what happens next → booking widget at `#book` → divider → form at `#intake` (name, email, phone, service wanted, message) → phone, email, address, hours and the Static Map beside it.

#### SEO floor — required on every LOCAL build

Each line is something the reference site got wrong. These tighten, not replace, the SEO Engineering Layer.

- **One H1 per page, in `<main>`, containing the service and the city.** Never use a heading tag for body text, a decorative symbol, a marquee, or the footer business name. Never pick a heading level for its font size.
- **Unique `<title>` per page, 50–60 characters**: `Service in City, ST | Business Name`. No builder leftovers ("Contact 2").
- **Unique meta description per page, ~150 characters**, with the service, the city and the action.
- **URLs named for the service** (`/tax-services`, not `/services-content`).
- **`LocalBusiness` JSON-LD on every page**, using the closest subtype (`AccountingService`, `Plumber`, `HairSalon`, `HVACBusiness`…): `name`, `address` or `areaServed`, `telephone`, `openingHoursSpecification`, `url`, `geo`, `sameAs`. A bare `WebSite` or `Organization` block is not enough for a local client.
- **City and state appear** in the hero, at least one H2, every title, and the footer.
- **Phone is a `tel:` link and email is a `mailto:` link** in header and footer.
- **Alt text on every content image**; `alt=""` on decorative ones.
- **Open Graph title, description and image on every page**, not just the home page.
- **Custom favicon.** No links to unused builder pages (`/cart`).
- **One canonical home URL.** Do not publish a duplicate `/home`.
- **Do not block AI crawlers** (GPTBot, ClaudeBot, Google-Extended) in `robots.txt` unless the client asks. Being readable by assistants is part of being found.
- **Home page total weight under 1.5 MB.** The reference shipped about 4 MB.
- **Submit every form once before handover** and confirm the lead arrives.

#### Accessibility

LOCAL builds meet WCAG 2.2 Level AA, applied while coding rather than checked afterwards. Minimum: 4.5:1 text contrast on all three surface tones, visible keyboard focus, `<details>` or real `<button aria-expanded>` for accordions, visible labels on every form field, 44px tap targets.

#### Responsive requirements

- **Desktop**: Who We Serve is 2- or 3-up; Services Grid is 3-up; Why Choose Us is 3-up; How It Works is a horizontal row.
- **Mobile**: full 1-column collapse. Services Grid stays a vertical list, not a horizontal scroller (each card is a ranking link people need to see). Sticky bottom bar with "Call" (`tel:` text affordance) and "Book" is allowed.
- **Test widths**: 360, 390, 768, 1366, 1440.

#### Theme adaptation

Do not apply DeskWolf property tokens (gold money moments, onyx) to client sites. Derive the three surface tones and one accent from the client's existing brand, then validate with the Theme pass. The primary booking button uses the accent everywhere; nothing else does.

#### Gotchas

- Don't publish a service page under 500 words and call it done.
- Don't put the city only in the footer.
- Don't use a PO Box as the schema address for a service-area business; use `areaServed` and omit the street address.
- Don't label a button "Call" unless it dials (see CTA-intent-routing).
- Don't ship a newsletter form with no destination.
- Don't copy the reference site's look. Cream background + serif display + one dark accent is also the most common AI-default palette, so only land there if the client's brand already lives there.
- Don't fake reviews, ratings, or "since YYYY" claims. Real or omit.
