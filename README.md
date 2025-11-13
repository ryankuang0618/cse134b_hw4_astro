# CSE134B HW4 - Astro Blog (Part 5)

A minimal blog built with Astro demonstrating static site generation with components and layouts.

## Features

- **Components**: 3 reusable components (Header, Footer, BlogCard)
- **Layouts**: Base Layout component for consistent page structure
- **Blog Posts**: 5 blog posts in markdown with frontmatter
- **Dynamic Routing**: Automatic route generation from markdown files
- **Zero JavaScript**: No JS shipped to the browser by default
- **Fast Builds**: Optimized static HTML generation

## Project Structure

```
cse134b_hw4_astro/
├── src/
│   ├── components/
│   │   ├── Header.astro       # Site navigation
│   │   ├── Footer.astro       # Site footer
│   │   └── BlogCard.astro     # Blog post preview card
│   ├── layouts/
│   │   └── Layout.astro       # Base page layout
│   └── pages/
│       ├── index.astro        # Home page with blog listing
│       ├── about.astro        # About page
│       └── blog/
│           ├── [...slug].astro              # Dynamic blog post template
│           ├── astro-static-sites.md        # Blog post
│           ├── modern-css-features.md       # Blog post
│           ├── javascript-async-patterns.md # Blog post
│           ├── web-performance.md           # Blog post
│           └── progressive-enhancement.md   # Blog post
├── package.json
├── astro.config.mjs
└── tsconfig.json
```

## Getting Started

### Installation

```bash
cd cse134b_hw4_astro
npm install
```

### Development

```bash
npm run dev
```

Visit `http://localhost:4321` to see the site.

**Note**: Click between "Home" and "About" pages to see the smooth View Transition animations (fade + slide effect).

### Build

```bash
npm run build
```

Generates static files in the `dist/` directory.

### Preview

```bash
npm run preview
```

Preview the built site locally.

## Deployment

### Cloudflare Pages

1. Push this repository to GitHub
2. Connect to Cloudflare Pages
3. Build command: `npm run build`
4. Build output directory: `dist`

### Netlify

1. Push this repository to GitHub
2. Connect to Netlify
3. Build command: `npm run build`
4. Publish directory: `dist`

## Key Astro Concepts Demonstrated

### 1. Component Reusability
- **Header.astro**: Navigation component used on all pages
- **Footer.astro**: Footer component used on all pages
- **BlogCard.astro**: Reusable card for blog post previews

### 2. Layouts
- **Layout.astro**: Base layout providing consistent structure, global styles, and meta tags

### 3. Dynamic Routes
- **[...slug].astro**: Generates individual pages for each markdown file

### 4. Content Collections
- Blog posts are markdown files with frontmatter metadata
- Automatic sorting by date
- Formatted dates and read times

### 5. Zero JavaScript
- Static HTML generated at build time
- No JS shipped to browser unless explicitly added
- Fast page loads and excellent performance

## Blog Posts

1. **My Meta Internship: Optimizing GraphQL** (Feb 15, 2025)
2. **Building a Smart Glasses System** (Feb 10, 2025)
3. **IBM: Building a Warehouse Management System** (Feb 5, 2025)
4. **Lessons from My First Internship** (Jan 28, 2025)
5. **Lessons from Production Systems** (Jan 20, 2025)
6. **Building a Cross-Platform Mobile App** (Jan 15, 2025)



**How to see it:**
1. Run `npm run dev`
2. Click between "Home" and "About" in the navigation
3. Observe the smooth fade + slide animation

**Features:**
- Custom fade + slide animations (600ms total)
- Persistent header (no flickering)
- Zero manual JavaScript required (Astro built-in)

## Performance Benefits

- **Minimal JavaScript**: Only View Transitions API polyfill when needed
- **Optimized HTML**: Clean, semantic HTML generated at build time
- **Fast Navigation**: Pre-rendered pages with smooth transitions
- **SEO Friendly**: Search engines can easily crawl static HTML

## Development Notes

- Astro components use `.astro` extension
- Frontmatter (---) contains component logic
- Template section contains HTML-like markup
- Scoped styles per component
- Global styles in Layout component

## License

MIT

