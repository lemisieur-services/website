# lemisieur.com

A small, link-in-bio style landing page for GitHub Pages. The page is built with
Jekyll, which GitHub Pages supports out of the box.

## Edit the page

Edit [`_data/links.yml`](_data/links.yml) to change the name and links. The `bio`
is used as the page's description for search engines. Each link has a `title`,
`description`, `url`, and short `label`. Links appear in the order listed; add
or remove entries as needed. Use full URLs such as `https://example.com`, or a
`mailto:` URL for email.

The LinkedIn, Threads, YouTube, and Apple Music URLs are placeholders. Replace
the `example.com` URLs in `_data/links.yml` with your profile URLs and update
their labels before publishing.

`avatar` controls the profile image and browser icon; it defaults to your GitHub
avatar, which updates when you change it on GitHub. Remove `avatar` to show the
configured `initials` and the default browser icon instead.

Each link can also have an optional `icon` pointing to an image. Use an HTTPS
URL or a site-relative path such as `/assets/icons/mail.svg`. Add your own
images under `assets/icons/`, or use the included icons. Links without an icon
show their position in the list instead. Local avatar paths work the same way.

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
