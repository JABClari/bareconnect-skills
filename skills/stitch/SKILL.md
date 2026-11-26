# Stitch — BareX Custom Code data binding

**What it is.** Stitch is Bareconnect's server-side template engine for **BareX Custom Code** sections. You write plain HTML/CSS, drop in Stitch tokens where you want live store data, and Bareconnect renders the real products, categories, collections and pages into the page **on the server** before it reaches the browser. No API calls, no keys, no JavaScript — the data is already in the HTML.

Use this skill when you are writing (or an AI assistant like Ada is generating) a **Custom Code section** inside the BareX builder and you want it to show real catalogue data instead of hard-coded placeholders.

> Stitch runs **inside the Bareconnect admin's BareX builder**, not from an external storefront. For building a storefront on your own frontend with a publishable key, use the `ai-engine-connect` skill instead.

---

## Token syntax

### 1. Single value — `{{ entity.slug.property }}`

| Part | Meaning |
|------|---------|
| `entity` | `product`, `category`, `collection`, or `page` |
| `slug` | the item's URL slug (e.g. `nike-air-1`) |
| `property` | the field to render (see the property tables below) |

```html
<h2>{{ product.nike-air-1.name }}</h2>
<img src="{{ category.dresses.image }}" alt="Dresses">
<a href="{{ collection.summer-sale.url }}">Shop Summer Sale</a>
<a href="{{ page.about.url }}">About Us</a>
```

An **unresolved token** (unknown slug or entity) renders as an empty string — it never errors on the live store. Design around that: pair risky lookups with a conditional.

### 2. Loop — `{{ for VAR in SOURCE }} … {{ end }}`

```html
{{ for item in category.dresses.products }}
<div class="card">
  <img src="{{ item.image }}" alt="{{ item.name }}">
  <p>{{ item.name }}</p>
  <strong>{{ item.price }}</strong>
</div>
{{ end }}
```

- `VAR` is any name you choose; use it as `{{ VAR.property }}` inside the body.
- Loops close with `{{ end }}`.
- **Max 50 items** per loop (anti-abuse cap).
- Loops are resolved **before** conditionals and single tokens.

### 3. Conditional — `{{ if VAR.property }} … {{ endif }}`

Renders the block only when the property is a **non-empty string** (empty, missing, or unknown slug = falsy).

```html
{{ for p in collection.sale.products }}
<div class="item">
  <strong>{{ p.price }}</strong>
  {{ if p.comparePrice }}
  <s class="was">{{ p.comparePrice }}</s>
  <span class="badge">Sale</span>
  {{ endif }}
</div>
{{ end }}
```

> **Conditionals close with `{{ endif }}`, loops close with `{{ end }}`.** They are different on purpose — an `{{ if }}` nested in a `{{ for }}` would otherwise close the loop early. Never use `{{ end }}` to close an `{{ if }}`.

Condition forms: `{{ if loopVar.property }}` inside a loop, or `{{ if entity.slug.property }}` at the top level.

---

## Entities & properties

### Product
`name` · `slug` · `price` (pre-formatted, e.g. `GHS 120.00`) · `comparePrice` (empty when not on sale) · `image` · `images` (comma-separated URLs) · `url` (`/product/slug`) · `description` (HTML stripped) · `category` (parent slug) · `collections` (comma-separated slugs)

- **Never prefix `{{ ...price }}` with a currency symbol** — the value is already fully formatted.
- `comparePrice` is empty unless a compare price is set; always guard it with `{{ if VAR.comparePrice }}`.

### Category
`name` · `slug` · `description` · `image` · `url` (`/category/slug`) · `productCount`

### Collection
`name` · `slug` · `description` · `image` · `url` (`/collections/slug`) · `productCount`

### Page
`title` · `slug` · `description` · `url`

---

## Global list sources (loop over these)

| Source | Returns |
|--------|---------|
| `products` | all active products |
| `categories` | all categories |
| `collections` | all collections |
| `pages` | all store pages |
| `category.SLUG.products` | active products in that category |
| `collection.SLUG.products` | active products in that collection |

---

## Recipes

**Featured product hero (only renders when the product exists):**
```html
{{ if product.featured-drop.name }}
<section class="hero">
  <h1>{{ product.featured-drop.name }}</h1>
  <p>{{ product.featured-drop.description }}</p>
  <a href="{{ product.featured-drop.url }}">Shop now</a>
</section>
{{ endif }}
```

**Product grid for the whole store, with a compare-price strike:**
```html
<div class="grid">
{{ for product in products }}
  <a class="card" href="{{ product.url }}">
    <img src="{{ product.image }}" alt="{{ product.name }}">
    <p>{{ product.name }}</p>
    <strong>{{ product.price }}</strong>
    {{ if product.comparePrice }}<s>{{ product.comparePrice }}</s>{{ endif }}
  </a>
{{ end }}
</div>
```

**Category menu with counts:**
```html
<nav>
{{ for cat in categories }}
  <a href="{{ cat.url }}">{{ cat.name }} ({{ cat.productCount }})</a>
{{ end }}
</nav>
```

---

## Rules & limits

- Stitch only **reads published catalogue data** — it cannot touch orders, customers, cost/profit, drafts or any admin data.
- Tokens resolve server-side, so the output is plain HTML — good for SEO and first paint.
- Keep loops under 50 items; paginate or scope with a category/collection source for large catalogues.
- Style with your own CSS/classes in the same Custom Code section; Stitch only fills in the data.
