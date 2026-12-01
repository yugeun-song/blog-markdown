# blog-markdown

Posts for [vmfault.dev](https://vmfault.dev). The [blog](https://github.com/yugeun-song/blog) engine mounts this repo at `content/` (and reads `../blog-markdown` locally when `content/` is uninitialized, or syncs `.build-cache/content` on Cloudflare Pages). A push to `main` runs `.github/workflows/notify.yml`, which triggers the Cloudflare Pages deploy hook (`CLOUDFLARE_DEPLOY_HOOK`) to deploy the site without committing to the engine repository.

## Layout

One directory per post. Its kebab-case ASCII name is the URL slug: `ftrace-usage/` → `/posts/ftrace-usage/`.

- `meta.json`: metadata
- `index.md`: body without frontmatter. The first line is `# Title`.
- `source-snippets.json`: kernel source excerpts, written by the engine's `resolve_kernel.py`
- anything else: assets, referenced by relative path (`./foo.png`) and published next to the page. A PNG may have a lossless `.webp` twin, which browsers get instead.

## meta.json

| Field | Type | Required | Notes |
|---|---|---|---|
| `title` | string | yes | equals the `# Title` line |
| `date` | string | yes | `YYYY-MM-DD`; sort key |
| `tags` | string[] | yes | lowercase ASCII |
| `excerpt` | string | yes | card text and search snippet |
| `series` | string or string[] | no | `category/subcategory` such as `linux-kernel/net`; one tier (`bash`) is fine. The URL replaces `/` with `-`. A list puts the post in each series. |
| `seriesOrder` | number or number[] | no | 1-based topical order (prerequisites first), not chronological. With a `series` list, a list of the same length: one order per series, in the same position. |
| `history` | boolean or object | no | the change history under the post. Left out or `true`: the commits of this repository that changed the post's `index.md`. `{"repo": "https://github.com/<owner>/<name>", "path": "<file>"}`: the commits of that public repository's file, such as the original a post is converted from. `false`: no history. |

Tags and series are separate namespaces. Writing rules: [docs/agent-guide.md](docs/agent-guide.md).

Single branch `main`; roll back with `git revert`.

## License

Posts and their example code are under [0BSD](LICENSE). Source quoted from other projects stays under the license of the file it comes from, as [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES) states. That covers `source-snippets.json` and every quoted code block, such as a fence after a `source-ref` marker. The file has a section for each quoted project, with `Project:` (the name a quote resolves to), `Licenses:`, its source, copyright and thanks, and the full texts of those licenses; the blog build copies the sections of the projects the posts quote into the site's notices, and stops on a quote of a project without one.
