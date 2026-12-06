# pauljohannssen.dev

Source of my personal website, **[pauljohannssen.dev](https://www.pauljohannssen.dev)**: projects, write-ups and CV.

Built with Next.js, MDX and [Once UI](https://once-ui.com), based on the [Magic Portfolio](https://github.com/once-ui-system/magic-portfolio) template by Lorant One.

## Content

| Path | What's there |
|---|---|
| `src/resources/content.tsx` | Profile, about page / CV, and social links |
| `src/app/work/projects/*.mdx` | Project write-ups (BIDS-Eye, NeuroDaRe, Noten und Neuronen, …) |
| `src/app/blog/posts/*.mdx` | Blog posts |
| `src/resources/once-ui.config.ts` | Theme and site configuration |

## Run locally

```bash
npm install
npm run dev        # http://localhost:3000
npm run build      # production build
```

Requires Node.js 20.9 or later (Next.js 16).

## License

The template is licensed under [CC BY-NC 4.0](LICENSE) by Once UI. Attribution is required and commercial use is not allowed. The written content and images on the site are my own.
