# INNOTEX Portal Blog – deploy notes

1. Choose a Netlify site name first, then in VS Code press Ctrl+Shift+H and replace
   `https://YOUR-INNOTEX-BLOG.netlify.app`  ->  your real blog URL (no trailing slash).
   It appears in index.html, privacy.html, terms.html, sitemap.xml and robots.txt.
2. All files live in one flat place (no folders). Upload them all together to GitHub (drag and drop), or drag them to app.netlify.com/drop.
3. Google Search Console: add the property, submit `sitemap.xml`, then Request indexing for the home page.
4. Facebook Sharing Debugger: paste the URL and press "Scrape Again".
5. All screenshots use sample data ("Sample Student 01..."). No real student names appear anywhere.
