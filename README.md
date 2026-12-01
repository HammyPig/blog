# Blog

A Hugo blog containing both plain markdown (`.md`) files and Quarto documents
(`.qmd`) with Python code. Hugo reads the `.md` files directly. Quarto runs the
code in the `.qmd` files and writes markdown into `_rendered/`; Hugo builds the
site from `content/` and `_rendered/` together.

## How it was set up

1. Create the Hugo project.

   ```sh
   hugo new project blog
   ```

2. Install Quarto through uv.

   ```sh
   uv init --bare --python 3.15
   uv add "quarto-cli==1.11.9"
   ```

3. Write `_quarto.yml` by hand so Quarto renders into `_rendered/`, and mount
   that folder as content in `hugo.toml`. The rendered output is committed so
   that a post stays as it was rendered, instead of being re-rendered and
   perhaps breaking at a later date.

## Usage

Quarto posts live at `content/posts/<slug>/index.qmd` with `format: hugo-md`
and `jupyter: python3` in their front matter. Plain markdown files go in
`content/` as in any Hugo site.

```sh
uv run quarto preview   # live preview
```

Commit `content/` and `_rendered/`. `_freeze/` is ignored.
