
## Blog Technology

The blog is primarily written using MDX markdown and has minimal JavaScript logic:

- You can browse MDX files directly, using this GitHub repository as the web static content host.
- You can run a NEXT.js development host, to render content on your local computer in watch mode.
- You can run `./deploy-local.sh`, to use the Express HTTP server and serve local release builds.
- I can run `./deploy-aws.sh` to deploy release builds to a content delivery network.

I use the following plugins so that standard GitHub behaviours work in NEXT.js:

| Plugin | Usage |
| ------ | ----- |
| remark-gfm-no-autolink | Render GitHub tables as HTML tables |
| remark-prism | Syntax highlighting for code snippets |
| rehype-slug | Add ids to h3 subheadings so that they render as links |
