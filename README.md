# joaquinonsoft.github.io

Source code of **[Joaquín on Software](https://www.joaquinonsoft.com)**, a personal blog about
software development, with articles (mostly in Spanish) on OpenText Media Management (OTMM),
TeamSite, Output Transformation Server, Nuxeo and other enterprise content management topics.

The site is built with [Jekyll](https://jekyllrb.com/) and the
[Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) theme (loaded as a
`remote_theme`), and it is published with [GitHub Pages](https://pages.github.com/).

## Project structure

| Path                   | Content                                                                         |
|------------------------|---------------------------------------------------------------------------------|
| `_config.yml`          | Site settings: title, author, theme skin, plugins, pagination, defaults.        |
| `_posts/`              | Published articles in Markdown, named `YYYY-MM-DD-title.md`.                    |
| `_unpublished_posts/`  | Work-in-progress articles. Jekyll does not build this folder.                   |
| `_pages/`              | Standalone pages, such as the tag archive (`/tags/`).                           |
| `assets/css/main.scss` | Loads the theme styles plus custom CSS (one-column post grid on the home page). |
| `images/`              | Images used by the posts.                                                       |
| `index.html`           | Home page: list of recent posts with their teaser image and excerpt.            |
| `CNAME`                | Custom domain used by GitHub Pages.                                             |

## Requirements

To run the site locally you need:

- **Ruby** 3.x (tested with Ruby 3.3) with its development headers.
- **Bundler**, the Ruby dependency manager.
- A **C compiler and make** (`build-essential`), plus `zlib`, to build some native gems.

The exact Jekyll and plugin versions are defined by the `github-pages` gem in the `Gemfile`,
so the local build matches the one GitHub Pages runs (Jekyll 3.10).

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install ruby-full build-essential zlib1g-dev
gem install --user-install bundler
```

If the `bundle` command is not found afterwards, add the user gem folder to your `PATH`
(for example in `~/.bashrc`):

```bash
export PATH="$(ruby -e 'print Gem.user_dir')/bin:$PATH"
```

### macOS and Windows

Follow the official Jekyll installation guides for
[macOS](https://jekyllrb.com/docs/installation/macos/) or
[Windows](https://jekyllrb.com/docs/installation/windows/), then install Bundler with
`gem install bundler`.

## Running the site locally

1. Clone the repository and enter it:

   ```bash
   git clone https://github.com/joaquinOnSoft/joaquinonsoft.github.io.git
   cd joaquinonsoft.github.io
   ```

2. Install the dependencies inside the project (in `vendor/bundle`, so no `sudo` is needed):

   ```bash
   bundle config set --local path vendor/bundle
   bundle install
   ```

3. Start the local server:

   ```bash
   bundle exec jekyll serve
   ```

4. Open <http://localhost:4000> in your browser.

Jekyll rebuilds the site when a file changes; reload the browser to see the result.
Changes to `_config.yml` are the exception: stop the server (`Ctrl+C`) and start it again.

The generated site is written to `_site/`. That folder, `vendor/` and `.bundle/` are local
files and are excluded from git in `.gitignore`.

## Writing a post

Create a Markdown file in `_posts/` named `YYYY-MM-DD-post-title.md` with this front matter:

```yaml
---
title: "Post title"
header:
  image: /images/post-image.png    # header image of the article
  teaser: /images/post-image.png   # image shown on the home page
  og_image: /images/post-image.png # image used when sharing on social networks
tags:
  - OpenText
  - TeamSite
last_modified_at: 2024-01-31T10:00:00-04:00
---
```

- The **first paragraph** of the post is used as the excerpt on the home page.
- Tags link to the tag archive at `/tags/`.
- If a code block contains `{{ ... }}` or `{% ... %}` (for example Polymer or Angular
  templates), wrap it in `{% raw %}` and `{% endraw %}`. Otherwise Jekyll treats it as Liquid
  and the code is shown empty.

## Publishing

Push to the default branch of the repository. GitHub Pages builds and publishes the site
automatically, usually within a few minutes.
