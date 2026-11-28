# Kadeh

A Turkish-language editorial guide to drinks and cocktail culture, built around a browsable catalog of structured reference content.

**Status:** Web project · **Stack:** React · Vite · React Router · Tailwind CSS

## What it does

- Browses categories and detailed entries with tags, tasting profiles, serving notes and food pairings.
- Uses a shared content schema for a growing catalog and supports metadata for individual pages.
- Generates a sitemap as part of the build.

## Getting started

```sh
npm ci
npm run dev
```

## Project structure

- [`src/`](./src/) contains the catalog, routes and page components.
- [`scripts/`](./scripts/) supports build-time sitemap generation.
- [`public/`](./public/) holds public assets.

## Validation

Run `npm run build` and use `npm run preview` to check the production output.

## Documentation

- [Project and content model](./PROJECT.md)
- [Improvement tracker](./IMPROVEMENT_TRACKER.md)

## License

See [LICENSE](./LICENSE).
