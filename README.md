# Recursive Curiosity

Run `npm ci` after cloning, then `npm run dev`. Run `npm run build` to generate the static site in `dist/`.

Writing lives in `src/pages/writing/`. Copy a Markdown file and change the filename, title, description, topic and date (YYYY-MM-DD). The index sorts newest first. Every file here is included in the build.

Edit Projects and About in `src/pages/`, and shared navigation in `src/layouts/Site.astro`.

## Publishing

[recursivecuriosity.dev](https://recursivecuriosity.dev) runs on Cloudflare Pages. Deploy from a clean main branch after pushing your changes to GitHub. Git pushes alone do not deploy the site.

```sh
npm run build
npx wrangler@4.177.0 pages deploy dist --project-name recursivecuriosity --branch main
```
