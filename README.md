## Static Site Generator

A custom static site generator written in C.

## Usage

```bash
scripts/generate
```

### Static Git Pages

Generate static [`stagit`](https://codemadness.org/git/stagit/file/README.html)
pages for the projects listed in `content/index.md`:

```bash
scripts/generate
scripts/stagit
```

`stagit` reads the generated `build/index.html` with `htmlq`, so the site must
be generated first. Projects without a GitHub link are skipped. The pages are
written to `build/git`. Repositories are mirrored under `.cache/stagit/repos`,
so later runs only fetch new commits.

Each repository is also published as a bare repository at
`build/git/<name>.git`, prepared for dumb HTTP with `git update-server-info`.
Clone it directly from the site:

```bash
git clone https://unitehenry.com/git/openpod.git
```

Generated pages are styled with `static/git/style.css` and deployed by the
build workflow. The git pages require `stagit`,
[`libgit2`](https://libgit2.org), and [`htmlq`](https://github.com/mgdm/htmlq).

### Dependencies

The following dependencies are required to run this program:

- [`gcc`](https://gcc.gnu.org)
- [`pandoc`](https://pandoc.org)

## Development

```bash
scripts/serve
```

There is a script to make recompilation easier for editing content. It will start a dev server on `http://localhost:8080` and rebuild any pages that change under `content` or `static` directories.
