# Shahkar Ul Hassan | Research and software portfolio

A static HTML, CSS and JavaScript website. All paths are relative. There is no build step, database, external font or API key. Open index.html to preview the site locally.

## Publish on GitHub Pages

1. Extract the archive. Create a public repository named portfolio, or use YOUR-USERNAME.github.io for a personal root site.
2. Upload the extracted files and the entire assets folder to the main branch. Keep index.html at the repository root. Do not upload the ZIP as a single file.
3. In Settings → Pages, select Deploy from a branch, main and /(root). Save.
4. After the deployment succeeds, use Visit site. For a repository named portfolio, the address normally follows https://YOUR-USERNAME.github.io/portfolio/ .
5. Check the CV, research figures and email on the published site. Verify the professional profile links and manuscript status before sharing the URL.

## Maintenance

- index.html is the landing page. research.html contains manuscript status. projects.html links to four case studies. about.html and contact.html cover background and contact details.
- assets/style.css holds responsive styles. assets/site.js contains the interactive behavior and rounded summary metrics from the thesis sensitivity analysis. The research explorer uses figures from thesis Fig. 4-4. The doorway counter uses synthetic events.
- Replace assets/Shahkar-CV.pdf and assets/Research-Portfolio.pdf when updating the documents. Preserve the filenames or update the links.
- To preview over HTTP, run python3 -m http.server 8000 from this folder, then open http://localhost:8000/ .
- Publishing makes the portrait, academic average, professional email, research excerpts, and downloadable PDFs public. The contact links use the visitor’s own email application.

[GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
