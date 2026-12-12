# Muhammad Hassan — academic and applied research website

A self-contained, minimalist Hugo website inspired by the academic design of Pascal Michaillat's [Minimalist Hugo template](https://github.com/pmichaillat/hugo-website) (PaperMod). This package uses original lightweight layouts and CSS, not a vendored copy of the upstream theme. No Node, npm, external font, theme installation, database, analytics tracker, or backend is required.

## Start here

1. Extract this ZIP. The repository root contains `hugo.yaml`, `content/`, `layouts/`, `static/`, and `.github/`.
2. Review the site content and public CV. The phone numbers and referee's contact details have been removed from the public PDF. The PDF still contains your CV's manuscript titles, so review those before publishing. The website itself does not list unpublished manuscript titles or unverified mentorship award status. It includes the 2026 privacy workforce preprint in addition to the latest CV's publication records. Ph.D. conferral in 2026 is confirmed by Muhammad Hassan; the specific month is not provided. The 2027 judging role is anticipated.
3. Install Hugo (the included CI workflow pins Hugo 0.128.2) using https://gohugo.io/installation/ . On macOS, `brew install hugo` installs the current version. On Windows, `winget install Hugo.Hugo.Extended` is one option. To match the CI version exactly, download 0.128.2 from https://github.com/gohugoio/hugo/releases/tag/v0.128.2 .
4. From the extracted root run `hugo server` and visit http://localhost:1313/ . Run `hugo --gc --minify` to produce `public/`. This package was not compiled with Hugo in the creation environment (no Hugo binary/network); the equivalent static HTML preview was generated separately and checked. Check the Hugo build before switching the existing production website.

## Deploy to existing GitHub Pages (recommended)

Your current URL is https://mhassan11.github.io/ . Use the existing user-site repository (usually `mhassan11.github.io`). Do not create a second production site under a different name unless you intend to change your URL.

**Safe workflow using GitHub Desktop:**

- Sign in, clone the existing repository, and make sure you have a clean working tree. Confirm the production branch under Settings → Pages.
- Create a backup branch (e.g. `backup-before-hugo`) from the current default branch; publish the backup branch. Also retain a local copy. Return to the original branch and create a new working branch called `hugo-redesign`.
- In the cloned repository folder, replace the old site files with the contents of this source ZIP. Preserve the hidden `.git` directory, and review existing files such as domain verification files, CNAME, LICENSE, and old PDF URLs; retain anything that is still required. Remove obsolete old build/deployment workflows so there are no competing deployments. Ensure the hidden `.github/workflows/deploy.yml` from this package is copied.
- Open GitHub Desktop, review the diff, commit the changes to `hugo-redesign`, and push it. Run the local Hugo build first. Compare key routes and old external links. Merge into the production/default branch only when satisfied.
- In GitHub → repository → Settings → Pages → Build and deployment, select **GitHub Actions** as Source. In Settings → Actions → General, make sure Actions are permitted. The supplied workflow runs on pushes to `main` or `master`, or can be started manually with Actions → Build and deploy Hugo → Run workflow. If your default branch has another name, edit the branches list in `.github/workflows/deploy.yml`.
- Check Actions for build/deployment success. Open the Pages URL from the deployment record, then check every main page, publication links, CV, social links and mobile layout. If a build fails, read the error log before removing the old deployment. The backup branch is your rollback source; do not force-push or delete it.

**Important:** The static preview ZIP is a separate pre-rendered output. Use the Hugo source ZIP for long-term maintenance, not the static preview files. A static-only fallback can be published via branch-based Pages (or uploaded to Cloudflare Pages), but it will not regenerate Markdown changes automatically.

## Routine maintenance

| Change | File |
|---|---|
| Homepage bio | `content/_index.md` |
| Research theme | `content/research/<slug>.md` |
| Publication | `content/publications/<slug>.md` |
| Experience/skills/honors | `content/experience.md` |
| Teaching/mentorship/service | `content/teaching.md` |
| Recent highlights | `data/highlights.yaml` |
| CV | `static/files/muhammad-hassan-cv.pdf` (public-safe copy) |
| Headshot | `static/images/muhammad-hassan.jpg` |
| Social profiles/SEO/site URL | `hugo.yaml` |
| Fonts/colors | `static/css/site.css` |

To add a paper, duplicate an existing publication Markdown file or use `hugo new content publications/your-paper.md`. Fill in the exact title, all authors, year, venue, category (`Published / accepted` or `Preprints`), source URL (`paper`), short `description`, `topic`, optional `award`, optional `image`, and a brief body summary. The publication index is generated from these files. `selected: true` adds the paper to the homepage. `weight` controls display order (lower first). Link it to the relevant research theme by adding its filename without `.md` to that theme's `papers` list. Keep only about four featured publications at once. Use a final publisher DOI when known; preserve old URL slugs when updating a paper. Never list an unpublished draft as a published work.

## Search visibility checklist

- The site provides unique HTML titles and descriptions, canonical URLs, a sitemap, robots.txt, profile and scholarly-article JSON-LD, bibliographic citation tags, alt text, internal links, and social preview metadata. Google does not guarantee indexing or first-page ranking; these measures make content discoverable and understandable.
- After successful deployment, open https://search.google.com/search-console/ and add the URL-prefix property `https://mhassan11.github.io/`. Choose a verification method (HTML file is convenient). Put the downloaded verification file directly into `static/`, commit and deploy, and click Verify. Submit `sitemap.xml`. Use URL Inspection to request indexing of the homepage and four main research pages, and monitor indexing, query impressions, and clicks.
- Check URLs before moving them; the existing website mostly uses sections on one page. Basic aliases are supplied for service, mentorship, talks, recognition, conferences and vita. Check any additional old paths or bookmarks and retain or alias them. GitHub Pages aliases use HTML redirects, not server-side HTTP 301s. Preserve previously shared PDF URLs where possible.
- Validate profile structured data with https://search.google.com/test/rich-results and the rendered website with https://pagespeed.web.dev/ . No claims about rankings or performance scores have been made before deployment.
- Add the same canonical website URL to LinkedIn, Google Scholar, ORCID, GitHub, your academic CV, and university/conference bios where permitted. Use a consistent name and research descriptions. Link new papers from the relevant research area instead of creating duplicate articles.
- Google Scholar inclusion is separate from ordinary Google Search. Citation tags help describe the publication pages, but these are summaries linking to original articles, not a guarantee of Scholar indexing. Prefer linking to official publication and open preprint records.

## Alternative free hosts

- Cloudflare Pages: https://developers.cloudflare.com/pages/framework-guides/deploy-a-hugo-site/ — connect Git repository, build command `hugo --gc --minify --baseURL https://YOUR-PROJECT.pages.dev/`, output `public`, environment variable `HUGO_VERSION=0.128.2`. If using another canonical production URL, substitute it. Set `baseURL` in `hugo.yaml` accordingly. Do not maintain duplicate indexable production copies.
- Netlify: https://www.netlify.com/ — import Git repository; included `netlify.toml` specifies build and publish directory. Free plan subject to usage/credit limits. Update base URL and public profile links if moving permanently.
- Vercel Hobby: https://vercel.com/docs/plans/hobby — suitable for personal/non-commercial sites; build with Hugo and publish `public/` or deploy the prebuilt static output. Check current plan terms. GitHub Pages is simpler for your existing address.

Free hosting does not include buying a custom domain. Choose one canonical URL; if moving later, update metadata, links, and Search Console and set redirects wherever possible.

## Verification and sources

Core content is based on the latest `Hassan_Academic_CV_Mentorship_Updated` CV, provided LinkedIn/project details, and your ORCID and GitHub URLs. Publication records use the CV's authors, titles, and publication status; the new preprint, healthcare chatbot paper, and demo are cross-referenced with arXiv. Student research awards are linked to UIUC's official 2026 award record. The Ph.D. conferral year is confirmed as 2026; no month, unconfirmed grants, research code or datasets are invented. Final digital twin paper URL is not supplied; the summary has no placeholder paper link. Publication links are included as available; not every external link was revalidated. The headshot is supplied by you. The static HTML preview was generated separately from the same Markdown and CSS, and checked in Chromium with desktop/mobile screenshots; local links were checked. Actual Hugo compilation and live GitHub deployment still require verification on your machine or GitHub Actions. The preview is not a deployed site.
