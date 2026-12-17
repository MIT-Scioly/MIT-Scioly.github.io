# MIT Science Olympiad Website

A basic site for competitors and coaches to get important information and official updates about the tournament.

## Getting Started

The site is constructed using [Hugo](https://gohugo.io/), a static site generator.
To get started, install Hugo by following [Hugo's installation guide](https://gohugo.io/installation/).
To build and serve the site locally, run `hugo server` from the root of this repository.
To generate the production build, run `hugo`.

## Deployment

The site is deployed with GitHub Pages through [`.github/workflows/hugo.yml`](/.github/workflows/hugo.yml).
In the repository settings, GitHub Pages should be configured to use `GitHub Actions` as the source.
Deployments run automatically on pushes to `master`.

## Archiving a Year's Site

After each tournament, the site for that year is preserved at `/archives/<year>/` before it is updated for the next year.
An archive must be the **built HTML output** of the site, not a copy of its source files.
Everything in `static/` is served exactly as is, so copied `.md` pages, layouts or config files will show up as raw text instead of rendered pages.
Archives live in `static/archives/<year>/`.

Do this before making any changes for the next year, so the build reflects the final state of the site.
The commands below use `2027` as an example; set `YEAR` to the year being archived.

1. Build the site into a temporary folder, telling Hugo it will be served from `/archives/<year>/`:

   ```sh
   YEAR=2027
   hugo --baseURL "https://scioly.mit.edu/archives/$YEAR/" -d "/tmp/archive-$YEAR"
   ```

2. Remove the older archives from the build output. They are already in `static/archives/`, and without this step every past archive gets copied again inside the new one. (`archives/index.html`, the Archives page itself, stays.)

   ```sh
   rm -rf "/tmp/archive-$YEAR"/archives/20??
   ```

3. Point root-relative links at the archive.
   The layouts and content use paths like `/assets/...` and `/results`, and `static/assets/js/navbar.js` builds the navbar from `const base = "/"`.
   If these aren't rewritten, the archived pages load the current site's CSS and send visitors to the current site's pages.
   Links to `/archives/...` (other years) and full `https://` URLs are left alone.

   ```sh
   find "/tmp/archive-$YEAR" -type f \( -name '*.html' -o -name '*.css' -o -name '*.js' -o -name '*.xml' \) \
     -exec perl -pi -e 's#((?:href|src|action)\s*=\s*["\x27]|url\(\s*["\x27]?|["\x27](?=/assets/))/(?!/|archives[/"\x27\#?])#${1}/archives/'"$YEAR"'/#g; s#const base = "/";#const base = "/archives/'"$YEAR"'/";#' {} +
   ```

4. Move the result into place:

   ```sh
   mv "/tmp/archive-$YEAR" "static/archives/$YEAR"
   ```

5. Run `hugo server` and check `http://localhost:1313/archives/<year>/`.
   Click through the navbar, a few pages and a blog post, and confirm that pages are styled and links stay under `/archives/<year>/`.
   Your browser's developer tools (Network tab) will show any CSS, JS or images that fail to load.

6. Add a section for the year to the top of `content/archives.html`, following the existing entries: the website link (`/archives/<year>`), final scores, exams and answer keys, and photos.

7. Commit the archive on its own (for example, "Archive 2027 site") before starting the next year's changes.

## Contributing

To contribute to the site, you should get write access to the repo from the online logistics director.
If multiple people are working on the site, then it is advisable that you use a branch-rebase workflow.

Code style is dictated in the `.editorconfig` file.
If you are using VS Code, you can download the [extension](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig) to automatically apply the right formatting settings.

See the [EditorConfig documentation](https://editorconfig.org/) for more information and for how to use EditorConfig on different editors.
