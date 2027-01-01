# Developing the site

The site is built with [Quartz](https://quartz.jzhao.xyz/). Pages are Markdown files in `content/`.

## Requirements

Node.js 22.22 or newer, and npm 10.9.2 or newer.

## Install

Run this the first time, and again after dependencies change:

```bash
npm ci
npx quartz plugin install
```

## Build and serve

```bash
npx quartz build --serve
```

Open http://localhost:8080. The site rebuilds when you save. Stop the server with `Ctrl+C`.

| Command                                | What it does                                 |
| -------------------------------------- | -------------------------------------------- |
| `npx quartz build`                     | Builds once into `public/`, without a server |
| `npx quartz build --serve --port 3000` | Serves on a different port                   |

## Preview in Obsidian

You can write and preview pages in [Obsidian](https://obsidian.md/): choose **Open folder as vault** and select the `content` folder.

Wikilinks and callouts work there, but the styling and layout differ from the site. Check with `npx quartz build --serve` before publishing.

## Publish

Pushing to `main` publishes the site to GitHub Pages with the workflow in `.github/workflows/deploy.yml`.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Missing packages or plugins | `npm ci`, then `npx quartz plugin install` |
| Sidebar links give 404 with `npx serve public` | Use `npx quartz build --serve`. The sidebar links include the `/ai-dev-guide` path from `baseUrl`, which only exists on the published site |
| Port already in use | Add `--port 3000` |
| Old pages or 404 after renaming a file | Restart the server and hard-reload the browser |
