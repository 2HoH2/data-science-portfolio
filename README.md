# Data Science Portfolio — HUANG Hao

The source of my data science portfolio site, published with GitHub Pages at
**https://2hoh2.github.io/data-science-portfolio/**.

## What is here

```
index.html    the whole site: one static page, CSS inlined, no JavaScript, no external requests
images/       the two figures shown on the page, copied from the featured project repository
.nojekyll     tells GitHub Pages to serve the files as they are, without Jekyll processing
```

## The featured project

Zhuhai housing prices: <https://github.com/2HoH2/zhuhai-housing>
Earlier work on returns to education: <https://github.com/2HoH2/data-science-project>

Both repositories ship an executed notebook, pinned dependencies and a README that states the
research question, where the data came from and under what terms, the methods, the findings and the
limitations.

## Editing and republishing

Clone, edit `index.html`, then commit and push to `main`. GitHub Pages redeploys automatically in
roughly a minute:

```bash
git clone https://github.com/2HoH2/data-science-portfolio.git
cd data-science-portfolio
$EDITOR index.html
git commit -am "Update portfolio content"
git push
```

## Deployment settings

- Source: `Deploy from a branch`
- Branch: `main`, folder `/(root)`
- The page is plain HTML, so `.nojekyll` is kept and no build step is involved.

## Accessibility and testing

- Semantic landmarks, one `h1`, headings in order, every image carries descriptive `alt` text.
- Colour contrast stays above 4.5:1 for body text; the layout reflows to a single column under 600px.
- Checked at 1440px and 390px widths; all links and both figures load from the published site.
- No analytics, no cookies, no third-party fonts or scripts, and no personal data beyond the name
  and the public repository links shown on the page.
