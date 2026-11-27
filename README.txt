VISIT LESOTHO WEBSITE - GITHUB PAGES

Files:
- index.html
- About.html
- Contact.html
- Destinations.html
- Gallery.html
- index.css, About.css, Contact.css, Destinations.css, Gallery.css

Each HTML page is linked to its own external CSS file using:
<link rel="stylesheet" type="text/css" href="filename.css">

The original page CSS has been moved out of the HTML pages. The page content and
existing JavaScript have been kept. Internal page links have been updated to use
the actual filenames in this folder so they work on GitHub Pages (which uses
case-sensitive file paths).

PUBLISH ON GITHUB:
1. Create a new repository on GitHub.
2. Upload all files in this folder to the repository's main/root folder.
3. Open the repository's Settings.
4. Select Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Select the main branch and /(root), then Save.
7. Wait for GitHub Pages to publish the site. Open the URL shown in Settings > Pages.

Keep each HTML file and its matching CSS file in the same folder. Image files used
by the pages should also be uploaded, keeping their filenames and capitalization
unchanged.

All five HTML pages use the single shared external stylesheet: styles.css.
