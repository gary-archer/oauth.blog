
## Blog Technology

The blog is primarily written using MDX markdown and has minimal JavaScript logic:

- You can browse this GitHub repository to read MDX files.
- You can run a NEXT.js development host to render content in watch mode.
- You can run `./deploy-local.sh` to render release builds in the Express web host.
- I can run `./deploy-aws.sh` to deploy release builds to a content delivery network.

I use the following plugins so that standard GitHub behaviours work in NEXT.js:

| Plugin | Usage |
| ------ | ----- |
| remark-gfm-no-autolink | Render GitHub tables as HTML tables |
| remark-prism | Syntax highlighting for code snippets |
| rehype-slug | Add ids to h3 subheadings so that they render as links |
