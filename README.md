# lemisieur.com

A small, link-in-bio style landing page for GitHub Pages. The page is built with
Jekyll, which GitHub Pages supports out of the box.

## Edit the page

Edit [`_data/links.yml`](_data/links.yml) to change the name, introduction, and
links. Each link has a `title`, `description`, `url`, and short `label`. Links
appear in the order listed; add or remove entries as needed. Use full URLs such
as `https://example.com`, or a `mailto:` URL for email.

The appearance lives in [`assets/css/style.css`](assets/css/style.css), and the
page template is [`index.html`](index.html).

## Publish

In the repository's **Settings → Pages**, choose **Deploy from a branch**, then
select the branch containing the site and the `/ (root)` folder. After saving,
GitHub will build and publish the site. Subsequent pushes to that branch update
the page.

To use `lemisieur.com`, configure it as a custom domain in the Pages settings
and follow GitHub's DNS verification and configuration instructions. The site
also works at the default GitHub Pages URL, including under a project path.

## Preview locally

With Ruby and Jekyll installed, run `jekyll serve` from the repository root and
open the local URL it prints. Changes to `_data/links.yml` are picked up when
Jekyll rebuilds the site.
