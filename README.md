# Website Asosiasi Pemimpin Digital Indonesia (APDI)

Official website of the Asosiasi Pemimpin Digital Indonesia (APDI), live at [pemimpindigital.id](https://www.pemimpindigital.id).

Built with [Astro](https://astro.build) and [shadcn/ui](https://ui.shadcn.com), based on the [astro-nomy](https://github.com/mickasmt/astro-nomy) template by [@miickasmt](https://twitter.com/miickasmt).

![blog](public/og.png)

## Tech Stack

- [Astro](https://astro.build) v7 with server-side rendering (`output: "server"`)
- [Tailwind CSS](https://tailwindcss.com) v4 via the `@tailwindcss/vite` plugin
- [React](https://react.dev) 19 for interactive components, [Alpine.js](https://alpinejs.dev) for lightweight interactions
- UI components built on [shadcn/ui](https://ui.shadcn.com) and [Radix UI](https://www.radix-ui.com)
- Blog, docs, guides and member profiles using **MDX / Markdown** and **Content Collections**
- Contact and newsletter forms via [Web3Forms](https://web3forms.com) and [Resend](https://resend.com)
- Deployed on [Vercel](https://vercel.com) using `@astrojs/vercel`

## Features

- Dark mode and view transitions
- Blog with categories, RSS feed (`/rss.xml`) and sitemap
- Member directory with individual member pages
- Docs and guides sections
- Responsive layout with a mobile navigation sheet

## Project Structure

```
├── public/            # Static assets (images, logos, fonts, favicon, OG images)
├── src/
│   ├── components/    # Astro and React components
│   ├── config/        # Site, navigation, marketing and docs configuration
│   ├── content/       # Content collections
│   │   ├── blog/
│   │   ├── docs/
│   │   ├── guides/
│   │   └── members/
│   ├── hooks/
│   ├── icons/
│   ├── layouts/
│   ├── lib/           # Helpers (Resend, Web3Forms, utilities)
│   ├── pages/         # File-based routes
│   ├── styles/
│   └── types/
├── astro.config.mjs
├── vercel.json        # Redirects website-apdi.vercel.app to the main domain
├── package.json
└── tsconfig.json
```

## Running Locally

Requirements: **Node.js 22.23.4 or newer** (required by Astro 7) and npm.

1. Install dependencies:

```sh
npm install
```

2. Copy the example environment file and fill in the values:

```sh
cp .env.example .env
```

| Variable               | Description                                              |
| ---------------------- | -------------------------------------------------------- |
| `WEB3FORMS_ACCESS_KEY` | Access key from [Web3Forms](https://web3forms.com)       |
| `RESEND_API`           | [Resend](https://resend.com) API key (for email sending) |

3. Start the development server at `http://localhost:4321`:

```sh
npm run dev
```

## Scripts

| Command           | Action                                   |
| ----------------- | ---------------------------------------- |
| `npm run dev`     | Start the local development server       |
| `npm run build`   | Build the production site to `./dist/`   |
| `npm run preview` | Preview the production build locally     |

## Deployment

The site is deployed on Vercel. Set `WEB3FORMS_ACCESS_KEY` and `RESEND_API` in the Vercel project's environment variables. Pushes to `master` trigger a production deployment.

## Dependency Security

The `overrides` field in `package.json` pins patched versions of transitive dependencies (`tar`, `postcss-selector-parser`, `path-to-regexp`) to resolve known vulnerabilities. Keep them in place until the parent packages release versions that include the fixes, and check with `npm audit` after updating dependencies.

## Credit

This site is based on the [astro-nomy](https://github.com/mickasmt/astro-nomy) template, which is in turn based on the example app [Taxonomy](https://tx.shadcn.com/) by shadcn.

## License

Licensed under the [MIT license](LICENCE.md).
