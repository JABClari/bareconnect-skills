---
name: bareconnect-embed
description: >-
  Build or fix a hand-built single-file HTML page that is pasted into the Bareconnect site builder
  as custom code (a custom HTML block or a full-page embed). Use when writing a new embed page, or
  when a page looks or behaves differently inside the builder than when opened on its own: white
  background showing through, wrong text colours, modals in the wrong place, the phone menu not
  opening, animations frozen or slow to start, the page cut off on the right, the page unstyled or
  blank after saving, or the file looking like a shrunken desktop page on a phone. Also when asked
  what is new in this skill.
---

# Bareconnect embed: hand-built pages inside the site builder

When the Bareconnect builder hosts your page, assume four things:

- Its CSS styles your bare elements.
- It wraps your page in sections that may have transforms.
- It adds your HTML after the browser has finished loading.
- It may give your elements zero size at first.

Build for all four from the start. The examples use the prefix `my-`. Pick your own short prefix and use it everywhere.

> For live store data (products, categories, collections, pages) inside the same custom code, see the `stitch` skill.

## What's new

Version 2026.12.12. When someone asks "what's new" in this skill, answer from this list, newest first.

- **2026.12.12**: ask for the live site address first and skip re-uploading images already on the site (section 31); check and correct the owner's own gallery and lightbox with three questions (section 32); show the image weight table before compressing (section 33).

**Tell people once.** When the skill runs on a project, read `skill_version_seen` in the project's `docs/site.json`. If it is missing or older than the version above, say the newer items in one or two plain lines before starting work ("Embed skill update: I now ask for your site address first, and show image weights before compressing."), then save the current version there. Say nothing when it is already current.

When you change this skill, add a dated line here and bump the version.

---

## 1. Size by the block, never the window (read this first)

This is the most common mistake. **The page does not get the browser window's width. It gets the width of the block the builder puts it in**, and that block is usually narrower:

- In the builder's editor, side panels take part of the screen. On a 1440px laptop the canvas may be 1000px, or 390px in the phone preview.
- On the live site, the builder may put the page in a column, a padded section, or a flex wrapper.

`@media (max-width: …)` and `vw` units read the window, so the page picks its desktop layout for a 1000px or 390px space and spills off the right edge. The navbar, hero and any wide mockup get cut off on the right.

Do this on every page, from the start:

1. **Every width breakpoint is a container query.** Wrap the content in an inner element that is the container, and write `@container my (max-width: 560px)` wherever you would have written `@media (max-width: 560px)`:

   ```css
   .my-root .my-cq { container: my / inline-size; }
   @container my (max-width: 560px) { .my-root .my-hero h1 { font-size: clamp(42px, 12.4cqi, 56px); } }
   ```

2. **Use `cqi`, not `vw`**, for anything that scales with width (`clamp(48px, 7cqi, 96px)`). `cqi` is 1% of the container's width.
3. **The container can't style itself from its own size.** Put rules for the whole page (body font size, line height) on its children: `@container my (…) { .my-cq > * { font-size: 14px; } }`.
4. **Add a sizer so the page fills its block, never more.** Containment means the content no longer gives the page a width, so a wrapper that sizes itself to its content collapses the page to 0px. Put a sizer before the container with a huge preferred width and a tiny minimum:

   ```html
   <div class="my-root" id="my-site"><div class="my-sizer" aria-hidden="true"></div><div class="my-cq"> …page… </div></div>
   ```
   ```css
   .my-root .my-sizer { display:block; height:0; overflow:hidden; visibility:hidden; font-size:40px; line-height:0; }
   .my-root .my-sizer::before { content: "x x x x x x x x …"; }   /* about 80 x's, spaces between, so it can wrap */
   .my-root:not(.my-portal) { overflow-x: clip; }
   ```

5. **Keep `@media` only for what really belongs to the screen:** `prefers-reduced-motion`, height (a phone turned sideways), and anything in the portal (section 6). A modal fixed to the screen sits outside the container, so its breakpoints stay `@media`.
6. **In JS, measure the page, not the window:** `MY_ROOT.clientWidth < 1080`, not `innerWidth < 1080`. `innerWidth` is still right for things fixed to the screen, like a confetti canvas.

**Test it in a narrow canvas, not just a narrow window.** Load the page in a 1440px window inside 1000px, 760px and 390px wrappers made of flex boxes, and check the page's width **equals** the wrapper's width. Check that it equals: "not wider" alone passes when the page has collapsed to 0. Window-only tests miss this bug completely. See section 15.

## 2. Namespace everything

- Prefix every class with `my-` and every CSS custom property with `--my-`. That covers CSS, HTML `class=""`, and JavaScript strings: `classList`, `querySelector`, `closest`, `className`, and HTML built in strings.
- Prefix IDs that are likely to clash, data attributes your scripts query, and URL debug parameters (`?my_t=` rather than `?t=`). The host may use the same names.
- Afterwards, list every class on the live page and check none are unprefixed:

```js
const s=new Set();document.querySelectorAll('[class]').forEach(e=>e.getAttribute('class').split(/\s+/).forEach(k=>k&&!k.startsWith('my-')&&s.add(k)));
```

(This check runs in the browser console, not inside the embed, so its backslash is fine. See section 23.)

## 3. One root that paints itself

Wrap the whole page in `<div class="my-root">`. Give the root its own background and text colour, with plain hex first and oklch second, so older browsers still get a colour:

```css
.my-root{position:relative;isolation:isolate;background-color:#07140E;background-color:oklch(16% 0.022 158);
  color:#EAEDE2;color:oklch(94% 0.014 120);font-family:var(--titleFontFamily,"Inter"),system-ui,sans-serif}
.my-root :where(h1,h2,h3,h4,p,li,summary,td,label){color:#EAEDE2}   /* beats host element rules, loses to your own classes */
.my-root :where(a){color:inherit;text-decoration:none}
```

`:where()` keeps that rule at the weight of a single class. It overrides the host's `h2{color:#111}` but never your own component classes, provided it comes first in your CSS.

Define the design tokens on `:root, .my-root`, so they still apply anywhere the root class is used.

**Don't write a CSS reset.** Bareconnect already ships one. Keep the host guard to one short rule set, about six lines: bare tags inherit colour, font, size, line height, letter spacing and text transform; links lose the underline; buttons lose the background; and the common icon sizes are restated. Margins on lists and paragraphs, button resets, `display` resets and bold or italic defaults are already handled. Only guard against Bareconnect's **theme**: it sets `h1,h2,h3,h4{color:var(--color-contrast-higher);line-height:var(--heading-line-height)}` and `h3{font-size:var(--text-lg)}`. Without an `inherit` guard, headings inside a dark card turn dark-on-dark.

## 4. Use the host's font

The builder already loads Inter, exposed as `var(--titleFontFamily)`. Use it with a fallback, and remove your own font downloads:

`--my-sans: var(--titleFontFamily,"Inter"),"InterFallback",system-ui,sans-serif;`

The builder gives you one font variable, not two. When the design uses two fonts (for example a display face for headlines and a mono face for body):

- Point the main font at the variable: `--my-f-display: var(--titleFontFamily,"Your Display Font"),Impact,sans-serif;`
- Keep a web font link for the second font only, trimmed to that family.
- Tell the person setting up the site which font and weight to pick in the builder. If the builder loads only 400/700, a 900 headline looks thin or faked-bold.
- Anything that must keep its own font, such as an app mockup inside a phone frame, must not read `--titleFontFamily`. Give it its own stack, or it will switch to the headline font.

Canvas text can't read CSS variables. Read the resolved font with `getComputedStyle(el).fontFamily` and pass that string to `ctx.font`.

## 5. No iframes

Draw animations in the page itself, on a `<canvas>` inside the section. Scope the animation's styles under a sub-prefix such as `.my-ms-*`.

When moving an iframe's script into the page:

- Point lookups at the new IDs.
- Watch for clashes: if two parts both use `[data-step]`, rename one (`[data-ms-step]`).
- Replace `postMessage` with a direct call (`window.MyStory.pause()`).
- Replace `document.body.classList` with a class on the animation's own container.

## 6. Modals, menus and anything `position:fixed`

A host section with `transform`, `filter` or `will-change` makes `fixed` position against that section instead of the screen. Your modal then opens halfway down the page.

Fix: when the page loads, move every overlay to the end of `<body>`. Put them inside a holder that keeps your styles but draws nothing itself:

```js
var p=document.createElement('div');p.className='my-root my-portal';
['demo','privacy','terms','mobile-menu'].forEach(function(id){var m=document.getElementById(id);if(m)p.appendChild(m);});
document.body.appendChild(p);
```

```css
.my-root.my-portal{display:contents;background:none}
.my-portal .my-dx{z-index:2147483000}   /* above the builder's own badge and controls */
```

For menus, the native `popover` avoids the portal entirely (section 22).

## 7. Scroll lock and sticky nav

- Lock scrolling on `<html>`, never `<body>`. Do it for modals too, not only the menu, and give each its own class (`my-menu-lock`, `my-modal-lock`) so closing one never unlocks the other. With `body{overflow:hidden}`, the body becomes the scroll container, so the sticky nav jumps back to the top of the page and its close button disappears.

  ```js
  document.documentElement.classList.add('my-menu-open');   /* html.my-menu-open{overflow:hidden} */
  ```

- Place the phone menu sheet under wherever the nav really is: `top = nav.getBoundingClientRect().bottom`.
- Cap the menu's height the same way (`innerHeight - nav bottom - a gap`) and let it scroll inside itself, so it still fits on a phone turned sideways.
- Show the full link bar only where it fits on one line. If links wrap ("What's / Inside"), move the burger breakpoint up until they don't (around 1120px is common). Add `white-space:nowrap` to the links, and hide anything that hangs off the link bar at the same breakpoint.

## 8. Background and scroll effects

- Don't use a full-screen `position:fixed` canvas driven by `window.scrollY`. Inside a builder it scrolls with the page, so the drawing lands in the wrong place, and the builder may have its own scroll box.
- Draw the effect inside the section it belongs to (`position:absolute; inset:0`).
- Measure scroll as `-section.getBoundingClientRect().top`.
- Listen with `document.addEventListener('scroll', fn, {passive:true, capture:true})` to catch any scroll container.
- Pause the loop when the section is off screen (`IntersectionObserver`) or the tab is hidden.
- Advance animations by elapsed time, not per frame, so phones in low-power mode at 30 fps run at the same speed. That includes small effects such as confetti and number count-ups, which otherwise run at half speed at 30 fps.

## 9. The page is added after load, or the script runs first

Builders often add your HTML after `DOMContentLoaded` has fired, so anything waiting for that event never runs. A phone menu wired up that way silently does nothing.

Some builders also run custom scripts before, or separately from, inserting the HTML. Then the first `document.querySelector` returns null and the whole script dies (`Cannot read properties of null (reading 'addEventListener')`), taking every interactive part with it. So wait for the DOM **and** the page's root:

```js
function myReady(f){
  var done=false;
  function go(){ if(done||!document.getElementById('my-site')) return false; done=true; f(); return true; }
  function wait(){ if(go()) return; var mo=new MutationObserver(function(){ if(go()) mo.disconnect(); }); mo.observe(document.documentElement,{childList:true,subtree:true}); }
  if(document.readyState==='loading') document.addEventListener('DOMContentLoaded',wait); else wait();
}
```

## 10. Zero size at start

When the script runs, the canvas may still be 0 x 0. Guard the layout code and let a `ResizeObserver` call it again once the element has a size:

```js
W=cv.clientWidth;H=cv.clientHeight;
if(W<2||H<2){W=H=0;CT=[];return;}      /* and in render(): if(!CT.length)return; */
```

Without this, the animation can crash or appear to start late.

## 11. Links and icons

- In-page links: `/#demo`, `/#faq`, assuming the page is served at the root. Leave external links, `mailto:` links and data URIs as they are. The `/#` links won't work when the file is opened straight from disk, so test through a local server: `python3 -m http.server`.
- Icons the host might restyle should carry their own size and drawing settings: `xmlns`, `width`/`height` attributes, a `viewBox`, and an inline `style="display:block;width:20px;height:20px;max-width:none;flex:0 0 20px"`. A host rule like `svg{width:100%}` would otherwise blow them up.

## 12. Styles at the top level, never inside the markup

**On Bareconnect, the `<style>` block and the font `<link>` go at the top level, before the page root.** Never put them inside it. Bareconnect keeps a top-level `<style>` and `<link>`, but strips any that sit inside the page markup.

```html
<meta charset="utf-8"> <meta name="viewport" …> <title>…</title>
<link rel="stylesheet" href="FONT_STYLESHEET_URL">
<style> … </style>
<div class="my-root" id="my-site"> …page… </div>
<script> … </script>
```

When the `<style>` is moved inside the root, the whole page goes unstyled in the editor:

- the builder's serif font shows everywhere
- the logo icon is blown up to full width
- the hidden phone menu shows (host CSS like `nav{display:flex}` overrides the browser's default for `[hidden]`)

**Check what the builder really does before restructuring for a theory.** Compare against a page that already works on it.

- **Never hide the root until the CSS arrives** (`style="opacity:0"` on the root, undone by the stylesheet). When the styles are missing, the live page is completely blank, though every word is in the HTML. An unstyled page that can still be read is better than a blank one. See section 22.
- If a page goes unstyled on Bareconnect, check two things first. Is any `<style>` nested inside the markup? Are there backslashes in the file (section 23)?

## 13. Make the file work on its own too

People will open the file straight on a phone to check it, and it will look broken there even if it's fine in the builder.

- Put these at the very top of the embed, before the styles and the root, so the browser puts them in `<head>`:

  ```html
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>Your page</title>
  ```

  Without the viewport, a phone draws the 980px desktop layout and shrinks it. The desktop nav shows with no burger, and the phone CSS never runs. Without the charset, `★` and `·` show as `â˜…` and `Â·`. Inside the builder the host already sets both, and the duplicates do no harm.
- Remove the browser's default 8px body margin only when the page is the whole body, so a builder block isn't affected: `body:has(> #my-site){margin:0}`.
- If the embed is generated by a script, make the same fixes in the generator, or the next build loses them.

## 14. Phone type and spacing

Desktop sizes scaled down by width still feel heavy on a phone, and monospace body fonts are wide. What works when the page is 560px wide or less (a container query, see section 1):

- Body text at 14px with line-height 1.65, down from 15px at 1.55.
- Hero headline `clamp(42px,12.4cqi,56px)`, section titles `clamp(34px,10cqi,44px)`, card titles 28px.
- A deliberate 24px side gutter (18px at 360px and below), more padding inside cards (about 22px), and more space between sections.
- Check 320, 360, 390 and 414 wide, plus a phone turned sideways, and confirm nothing runs past the right edge (`scrollWidth === clientWidth`).
- **Big wordmarks:** don't size a giant word with a font size. The builder's font may be twice as wide as yours, and the word overflows. Use SVG text stretched to the box instead: `<svg viewBox="0 0 1000 176" preserveAspectRatio="none"><text x="0" y="168" textLength="1000" lengthAdjust="spacingAndGlyphs">BRAND</text></svg>` at `width:100%`. It fits exactly at every width, in any font.

## 15. Test like the host

Check all of these, by hand or with your own Playwright script, with zero page errors in the console:

1. **Narrow canvas (section 1).** A 1440px window with the page inside flex wrappers 1000, 760 and 390 wide, plus real windows at 1280, 820, 390 and 320. The page's width must **equal** the wrapper's width every time, and no element may stick out past its right edge.
2. **Styles at the top level (section 12).** No `<style>` or stylesheet `<link>` inside the page markup, and at least one `<style>` above the root.
3. **Script first (section 9).** Run the scripts, then insert the HTML 500ms later. Every interactive part must appear and work, with no errors.
4. **Hostile CSS.** Add `html,body,section,div{background:#fff} h1,h2,p,li{color:#222} a{color:blue} button{...} svg{width:100%} canvas{max-width:50%}`. The page must look unchanged.
5. **Transformed wrapper.** Wrap `.my-root` in a `<section style="transform:translateZ(0)">`, scroll halfway, and open each modal. Each must be centred on screen.
6. **Late injection.** Load a blank page, then add the styles and nodes, re-creating each `<script>` so it runs. The menu, modals and animations must all work.
7. **Phone.** Use 390 x 844 with touch. Scroll down, open the menu, and check the nav is still at the top and the burger closes the menu. Slow the CPU six times (`Emulation.setCPUThrottlingRate`) and time the first frame.
8. **Leftovers.** No unprefixed classes or custom properties (the snippet in section 2). `--titleFontFamily` is the expected exception.
9. **Readable with JS off, and with CSS and JS stripped (section 22).** All content is in the HTML, the menu stays hidden, the headline is visible.
10. **Nothing below the fold starts hidden (section 22).** No section or paragraph sits under 0.3 opacity waiting for JS or a scroll.
11. **Builder-safe characters (section 23).** No backslashes, no emoji, no entities in the script.

Testing tips:

- Test the embed inside a small host page that has a viewport tag, as well as on its own. Without the tag, every width check runs at 980px and means nothing.
- Serve on a port nothing else is using, or the screenshots may show the wrong site.
- To check a scroll lock, scroll with the mouse wheel or a touch swipe. `window.scrollBy()` ignores `overflow:hidden` and will report a false failure.
- Icon size checks can be 1px off on elements that sway or rotate. That's the animation, not the host CSS.
- Measure the first **visible** SVG that isn't a logo. A wordmark is meant to be wide, and a hidden burger icon measures 0, so neither proves anything.
- Run one page at a time. Two runs in parallel compete for the CPU and the slow-phone paint check fails on timing alone.

## 16. Ask about the navbar first

Before building, ask: "Are you using Bareconnect's built-in navbar, or do you want the page to have its own?"

- **Built-in navbar:** add no navbar markup, styles or menu script. The page starts at the hero. An extra navbar or announcement bar has to be removed later if the builder's navbar is in use.
- **Own navbar:** build it, group all its CSS in one block (including its own media queries), and follow sections 6 and 7 for the menu.

## 17. Group every block with START / END comments

Every section of the page gets a matching comment before and after it, in all three languages, each using its own comment syntax:

- HTML: `<!-- ================= HERO START ================= -->` ... `<!-- ================= HERO END ================= -->`
- CSS: `/* ================= HERO START ================= */` ... `/* ================= HERO END ================= */`
- JS: `/* ================= HERO CAROUSEL START ================= */` ... `/* ================= HERO CAROUSEL END ================= */`

Rules:

- Keep a section's media queries inside its own CSS block, not in one shared block at the bottom, so a section can be found, moved or deleted in one piece.
- Use `/* */` in JS, never `//`. A builder that minifies or joins lines turns a `//` comment into one that swallows the rest of the script.
- Wrap the whole `<style>` and `<script>` in STYLES and SCRIPT START / END HTML comments too.

## 18. Never write Stitch tokens in comments or strings

Stitch reads `{{ ... }}` anywhere in the file, including inside HTML comments, CSS comments and JS strings. It does not know they are comments.

A header comment that mentions a loop token is parsed as a real loop. Everything from the comment down to the first end token is repeated once per product, and the page can grow to many thousands of pixels tall.

- In comments, describe a token in words: "one Stitch loop over all products", not the token itself.
- In JS, never put two braces together in a string. Build it: `'{'+'{'`.
- Check before shipping: `grep -n '{{' index.html` must only show real tokens.

## 19. Hand over SEO copy for every page, as plain text

When a page is done, write the SEO title and meta description for each page of the site (at least the home page and the shop page). The person running the site pastes these into the builder's SEO settings, so:

- Give them as plain text, ready to copy. Do not put them in the HTML as `<meta>` tags, and do not wrap them in code blocks.
- One block per page, labelled with the page name, then "SEO title" and "Meta description".
- **SEO title:** 50 to 60 characters. Put the main keyword first, then the brand: `Shop Skincare, Body Care & Fragrance | Brand Name`. The home page leads with the brand: `Brand Name | Genuine Skincare & Body Care`.
- **Meta description:** 120 to 155 characters, written as one or two plain sentences. Say what the page offers, name real products or brands the store carries, give one reason to buy (authentic, fast delivery), and end with an action (shop, order now).
- Use the store's real location and currency, and only claims the client has confirmed. No invented prices, discounts or delivery promises.
- Count the characters before handing over (`python3 -c "print(len('...'))"`), and don't repeat a title or description across pages.
- **Share image:** the builder fills `og:image` and `twitter:image` from the store's logo or social image. Set it in the builder's SEO settings. A 1200 x 630 card (photo, wordmark, headline) works well; render it from HTML so it can be remade.
- **Structured data (JSON-LD) never goes inside the embed.** A builder that re-runs your scripts without their `type` reads the JSON as code and throws. Paste it into the builder's SEO or head-code field instead. Home gets Organization + WebSite; product pages get BreadcrumbList + FAQPage, and only for questions the page shows.

## 20. Fit inside a flex or grid wrapper

Section 1 covers this fully: container plus sizer. The rules below are the older, partial fix and are still worth keeping.

Builders often place the page inside a flex or grid container. A flex or grid child is as wide as its content by default, so one long horizontal row (a product carousel, a ticker) widens the whole page past the phone screen, and the right side gets cut off. A row holding every product side by side can make the page over 1300px wide on a 390px phone.

- Give the root `width: 100%; min-width: 0; max-width: 100%;`.
- Give any horizontal scroll row `contain: inline-size;` so its contents can't widen the page.
- Give grid and flex children that hold text or rows `min-width: 0`.
- Test the page inside `<main style="display:flex">` and `<main style="display:grid">`, not only on its own. The page width must equal the screen width.

## 21. Remove the builder's section padding

The builder pads the section that holds the embed, which leaves an empty band (usually white) between the builder's navbar and the hero. When that band is a different colour from the page background, it is the builder's padding, not the page.

```css
:has(> .my-root),:has(> :only-child > .my-root) { padding-top: 0 !important; padding-bottom: 0 !important; }
```

- This reaches only the element holding the page and its wrapper, so the builder's other sections keep their spacing.
- Point it at the page root (`#my-site`, `.my-root`), never at the portal holder from section 6.
- If a gap is still there, it comes from a level this rule doesn't reach: set that section's padding to 0 in the builder.

## 22. Visible by default: CSS first, JS only for the heavy parts

Question every piece of JS: **does this need JS, or can CSS or plain HTML do it?** Keep JS for the heavy, interactive parts (an animated demo, price maths, a sign-up flow) and let everything else work with JS off. Before shipping, list what the script does and why each part needs it.

- **Never gate visibility on JS or late CSS.** No `opacity:0` waiting for a class, a scroll observer or a stylesheet. If that code never runs (the builder crashed, a script error, a slow phone), the content is gone. Pages that hid content until JS ran went blank when the script failed.
- **Reveals in pure CSS.** Scroll-driven animation, inside `@supports`, starting at 0.45 opacity, never 0:

  ```css
  @supports (animation-timeline: view()) { @media (prefers-reduced-motion: no-preference) {
    .my-root .my-mod { animation: my-rise linear both; animation-timeline: view(); animation-range: entry 0% entry 55%; } } }
  @keyframes my-rise { from { opacity: .45; translate: 0 18px; } }
  ```

  Browsers without it just show the content. If you must use JS for a reveal, hide only under `html.js` (a class the script itself adds first), and start at 0.35 opacity, never 0.
- **Put the starting content in the HTML.** If JS renders something from config (plan cards, toggles, a demo start screen), write the default output into the HTML, so it shows with no JS. JS then only re-renders after a click. One way: boot the page once in a headless browser and copy each container's `innerHTML` into the file.
- **Menus on the native `popover`.** `<button popovertarget="menu">` with `<nav id="menu" popover>`. The browser does open, close, Escape and tap-outside, and the menu sits in the top layer, so a builder transform can't trap it (no portal needed). Lock scroll with `html:has(#menu:popover-open){overflow:hidden}` and style the burger's X with `:has()`. JS only places it under the nav and closes it when a link is tapped.
- **Load order.** Wire up events once the DOM and the root exist (section 9). Start anything heavy or third-party (analytics, error tracking, motion) only after the window's `load` event, with a 4 second safety net in case a slow asset stalls it:

  ```js
  function myOnLoad(f){ var done=false; function go(){ if(done) return; done=true; f(); }
    if(document.readyState==='complete') go(); else { window.addEventListener('load',go); setTimeout(go,4000); } }
  ```

A typical split:

| Part | Needs JS? | How it works |
|---|---|---|
| Animated demo: screens, sound, confetti | Yes, the heavy animation | Runs on tap. The start screen is in the HTML |
| Price maths, plan prices on a toggle | Yes, for changes only | Default numbers are in the HTML; JS re-renders on a click |
| Sign-up flow and contact form | Yes | Through Docket (section 30) |
| Section reveals | No | CSS scroll-driven animation |
| Phone menu | Barely | Native popover; JS only places it |
| FAQ | No | `<details>` |
| Analytics and error tracking | Yes | After window load |

## 23. No backslashes, no emoji, no entities in the script

**Bareconnect corrupts backslashes.** It saves the custom code inside a JSON page record, and somewhere in that save and load a `\` gets mangled. On the live page Bareconnect's own app then fails to start, with an error in Bareconnect's `index.js`, not in yours:

```
SyntaxError: Expected ',' or '}' after property value in JSON at position 103613
    at JSON.parse … at Za.mounted (index.js…)
```

The server-rendered HTML is still in the page (you can see it in the inspector), but the step that applies your CSS and runs your JS never happens. The page looks unstyled, or blank if anything waits on JS (section 22).

Remove every backslash:

- Apostrophes in JS strings: write `you’re` with the typographic `’`, not `you\'re`.
- Regex: `[^0-9]` for `\D`, `[.]` for `\.`, `[+]` for `\+`, `[^@ ]` for `[^\s@]`, and a hyphen last in a class instead of `\-`.
- Newlines: `var NL = String.fromCharCode(10);` instead of `'\n'`.
- Control characters: loop over `charCodeAt` instead of `/[\u0000-\u001F]/`.
- No emoji or other astral characters either. They're the next thing a hand-rolled serializer gets wrong.
- Check: `grep -c '\\' index.html` must print 0.

**Bareconnect also decodes HTML entities when it saves.** A page can work when pasted into the editor, then disappear after saving. Pasting renders from the editor's memory; saving round-trips through Bareconnect's server. An escape helper that holds `'&quot;'` and `'&#39;'` as literal strings has them turned back into `"` and `'` on save, which breaks the stored JSON and the script.

- Never write an entity inside `<script>`. Build it at runtime from parts: `'&' + 'quot' + ';'`, or a map `{ '"': 'quot' }` joined with `'&' + name + ';'`.
- Entities in plain HTML text (`&amp;` in a heading) are fine. Only the script needs the check.
- Always test **after saving**, not just after pasting. The pasted preview tells you nothing about the save.

## 24. Audit the finished page: find the holes, ask, then fix

Before calling a page done, audit it the way its visitors and the client would, not only the way the browser does.

- **Facts we filled in.** List every number, spec, region, date or claim that came from you or from public data rather than from the client. Ask the client to confirm each one. Never present them as the client's own facts without saying so.
- **What the visitor will look for and not find.** For a B2B site: commercial headline terms, how to get a quote, proof (clients, partners, inspection), people, licences, legal footer, compliance. Ask whether each belongs on the page or comes after contact. Usually only the headline terms go on the page.
- **Dead or placeholder bits.** `href="#"`, lorem, "add photo" boxes, social links with no URL.
- **Technical.** Page weight, autoplay without a pause, modals that don't hold focus, SEO and share image, accessibility (section 29).
- Hand the audit over in three groups: must fix before launch, what visitors will look for, nice to have. Say which ones can be fixed now and which need answers from the client. Then fix what the client picks.

## 25. Compress every image and video for load speed

Pages on Bareconnect are often opened on slow mobile data. Every photo and video is compressed before it is handed over.

- **Images: JPEG, progressive and optimised, unless another format is asked for.** Grade and crop from the original, then encode at quality 70 to 75, progressive. A light denoise shrinks busy textures (grain, leaves) a lot with no visible loss.
- Size each image for its slot, at about 2x the largest size it is shown: full-width hero 1920 wide, cards 720 x 900, half-width photos 960 wide. A darkened background behind text can go to quality 60.
- Keep heroes under about 400 KB and cards under about 150 KB.
- **Videos:** H.264 MP4 with fast start (moov atom at the front), CRF around 26, no audio track for silent loops, 720p for background loops, plus a poster JPEG for the first frame. Keep a loop under about 3 MB.
- Keep the render in a script so the whole set can be remade from the originals after any change.

## 26. Keep only what the page uses

When the page is done, move every file the site does not use out of the project: candidate photos, old renders, superseded scripts, intermediate files. Move them somewhere recoverable rather than deleting them. The project then holds only:

- the originals the site is made from (not uploaded)
- an upload folder with exactly the files to upload, nothing else
- anything the client asked to keep for later, in its own clearly named folder

## 27. Name every upload by page and sequence

Name each file `<page>-<nn>-<what>.jpg` in the order it appears on the page, so the person uploading works in sequence and can see at a glance where each one goes: `home-01-hero-field.jpg`, `home-02-hero-field-small.jpg`, `product-01-hero.jpg`. A photo used on several pages keeps the name of the first page it appears on.

Group the files into numbered folders, one per upload batch, in page order: `01-home-hero/`, `02-home-process/`, and so on. Hand over an upload list with one table per folder (number, file, size, pages that use it). Generate it from the same image list the build uses, so it never drifts.

## 28. Ask for the Bareconnect URLs before uploading again

Before handing over images, ask: "Have you already uploaded any of these on Bareconnect?" If they have, take the URLs and put them straight into the HTML, so nothing is uploaded twice.

- Keep the URLs in one file, as `"file name": "url"`. The build swaps each image for its URL when it has one and keeps the local file when it doesn't.
- When new files are uploaded, ask for their URLs, paste them in, rebuild, and rerun the checks in section 15.
- **You can get the links from the live page.** Uploaded files show up in the live page's HTML as Bareconnect storage URLs ending in `?bcmid=<id>`, inside the custom-code JSON with escaped slashes. Fetch the live page, unescape `\/`, and match the file names. Keep the full URL including `?bcmid=`. Check each returns 200, and save them so you never need to ask again.
- **One `src` per image, never `srcset` or `<picture>`.** Image links are often swapped by hand in the builder. If only the `src` is replaced and a `srcset` still points at local files, browsers prefer the `srcset` and the live image breaks. Make the build refuse to output `srcset`, and have it list every image still on a local path.
- Before replacing a live embed, diff the live custom code against the rebuild (ignore Bareconnect's own `=""`, entity and SVG self-closing changes), so hand edits made in the builder are never overwritten without asking.

## 29. Accessibility and alt text are part of done

Run axe (WCAG 2.2 AA plus best practice) on every page at 1280 and 390, with animations turned off so half-faded reveals don't count. Fix everything except logotypes, which WCAG exempts from contrast.

- **Alt text:** every content photo says what is in it, plainly ("Shea nuts drying in the sun"). Decorative backgrounds, and images inside a link whose text already names the thing, get `alt=""` so a screen reader doesn't say it twice. The alt must match the photo: if the photo shows kernels, don't call it raw nuts in shell.
- **Contrast:** small gold or grey text on light backgrounds needs 4.5:1. Keep the brand colour for large type and shapes, and use a darker text shade (for example `--my-gold-ink`). Dimmed ASCII art is real text too.
- **Focus ring:** at least 3:1 against its background, so ink on light sections and white on dark ones. A faint brand-colour ring often fails.
- **Structure:** a `<main>`, no skip link (Bareconnect already ships one, and a second one shows in the host header), headings in order (footer column titles are not headings), `lang="en"` on `<html>` (set by script when the builder doesn't).
- **ASCII and drawings:** `role="img"` with an `aria-label` that says what it shows ("Harvest calendar. Maize: July to September..."), or `aria-hidden="true"` when the same facts are already in text next to it.
- **Motion:** anything that moves on its own for more than 5 seconds needs a visible pause button. Respect `prefers-reduced-motion`.
- **Modals:** keyboard focus stays inside the modal and returns to the button that opened it. With a popover, make the page behind it `inert` on `beforetoggle`, not `toggle`, or focus can't return to an inert button.

## 30. Forms go through Docket

Forms on the page (contact, RSVP, booking, sign-up) should collect through [Docket](https://docketforms.app), the forms service for Bareconnect sites, with spam protection built in.

- Mark the form `<form data-docket="FORM_ID">`.
- Paste the small Docket widget inline. It contains no backslashes, so section 23 still holds.
- To get a form id, get Docket at https://docketforms.app.

---

## 31. Start by asking for the live site address

Before building or rebuilding, ask the owner one question: "What is the web address of the site this goes on?" Save it in `docs/site.json` as `{ "url": "...", "pages": [...] }` so later sessions never ask again.

- Read the live page yourself (section 28): collect every uploaded image URL, and diff the live custom code against your file.
- Tell the owner plainly what is already there: "12 of these images are already on your site. You don't need to upload them again. Just paste the new code." Then list only the new files, numbered for upload (section 27).
- If the site isn't live yet, say so and carry on; ask again before handover.
- Never ask for builder logins. The public address is all you need.

## 32. Galleries and lightboxes: check and correct theirs

If the page has a photo grid, slider, certificate or document viewer, or anything that opens big on tap, let the owner keep the one they wrote. Don't swap in a package; check theirs and correct it. Hand-rolled viewers often break in the builder: a pop-up inside the transformed root loses its place, loses focus and can't scroll on a phone.

Guide the owner with three short questions, one at a time:

1. "Which pictures go in it?" (list the candidates from the page, with numbers)
2. "Grid, slider, or a filmstrip?"
3. "When someone taps a picture, should it open full size?"

Then correct their component against this list, and tell them what you fixed:

- The lightbox moves to `<body>`, not inside the root (section 6); scroll lock on `<html>` (section 7); focus stays inside and returns to the opener, Escape closes it (section 29).
- The slider uses native scroll-snap so a swipe follows the finger, with buttons for keyboard users.
- One `src` per picture, no `srcset` (section 28); `width`, `height` and alt text on each; lazy loading below the fold.
- Documents (licences, certificates) are images or a PDF link, never an iframe (section 5).
- Prefixed class names (section 2); no backslashes or entities in its script (section 23).
- Test open, swipe, Escape and close at 320 and 1440.

## 33. Tell the owner the page weight

Before handover, print an image weight table and hand it to the owner in plain words:

| # | File | Size | Shown at | Status |
|---|------|------|----------|--------|
| 1 | home-01-hero.jpg | 1.8 MB | 1920 wide | Too heavy, about 380 KB after compressing |

- Add up the total for each page and say it in one line: "This page loads 6.4 MB of pictures. Compressed, it's 1.9 MB."
- Flag anything over the section 25 limits (hero about 400 KB, card about 150 KB, loop video about 3 MB), and any picture more than 2x wider than its slot.
- Include images already on the live site (section 31). The builder does not compress uploads, so a heavy picture there is still heavy.
- Then ask one question: "Compress these 5 pictures?" On yes, compress (section 25), rename (section 27), and show the table again with before and after.

## Order of work for a new page

0. Ask for the live site address and read what's already uploaded (section 31)
1. Ask: built-in navbar or your own? (section 16)
2. Container queries and `cqi` from the first line of CSS, plus the sizer. Never `@media` widths or `vw` (section 1)
3. Prefix everything (section 2)
4. Styles and font links at the top level, before the root, with no opacity guard (section 12); root sized to fit a wrapper, builder section padding removed (sections 20, 21)
5. Host font (section 4)
6. Inline the animations (section 5)
7. Move overlays to the body, or use `popover` (sections 6, 22)
8. Lock scroll on `<html>` (section 7)
9. Section-local effects (section 8)
10. A ready function that waits for the root (section 9)
11. Zero-size guard (section 10)
12. `/#` links and self-sized icons (section 11)
13. Charset and viewport at the top, body margin reset (section 13)
14. Phone type scale and spacing, nav breakpoint where the links fit (sections 7, 14)
15. Group every block with START / END comments (section 17)
16. Grep for `{{` and confirm only real Stitch tokens remain (section 18)
17. List what the JS does; move anything that can be CSS or HTML out of it, and gate nothing on JS (section 22)
18. Zero backslashes, no emoji, no entities in the script; test after saving, not just after pasting (section 23)
19. Forms through Docket (section 30)
20. Run every check in section 15
21. Hand over SEO title and description for each page as plain text, JSON-LD as a separate snippet for the head-code field (section 19)
22. Run axe at 1280 and 390, fix everything, and check every alt text against its photo (section 29)
22b. If there is a gallery, slider or document viewer, ask the three questions and correct it (section 32)
23. Compress every image and video, sized for its slot, after showing the owner the weight table (sections 25, 33)
24. Ask whether any images are already on Bareconnect and use those URLs (section 28); name the rest `<page>-<nn>-<what>` in upload order with an upload list (section 27)
25. Move everything unused out of the project (section 26)
26. Audit the page and hand over the holes: must fix, what visitors will look for, nice to have (section 24)
