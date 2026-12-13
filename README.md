# Portfolio site

Static one-page site for Ahmed Dakhli. No build step, no JavaScript, no external requests: three files plus a self-hosted font.

## Files

- `index.html` — the page
- `styles.css` — all styling
- `fonts/inter-latin-wght.woff2` — Inter variable, latin subset (48 KB), self-hosted
- `favicon.svg` — icon

## Deploy to GitHub Pages

Option A, user site at `https://ahmeddakhli.github.io` (the `Ahmeddakhli.github.io` repo already exists):

```bash
git clone git@github.com:Ahmeddakhli/Ahmeddakhli.github.io.git
cp index.html styles.css favicon.svg Ahmeddakhli.github.io/
cp -r fonts Ahmeddakhli.github.io/
cd Ahmeddakhli.github.io
git add -A && git commit -m "Portfolio site" && git push
```

Pages serves the default branch automatically for that repo name.

Option B, project site at `https://ahmeddakhli.github.io/portfolio`:

```bash
# create a repo named "portfolio", push these files, then
# Settings -> Pages -> Source: Deploy from a branch -> main / root
```

## Custom domain

Add a file named `CNAME` containing the bare domain (for example `ahmeddakhli.com`), then at the DNS provider:

- apex domain: four `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- `www`: `CNAME` to `ahmeddakhli.github.io`

In the repo, Settings -> Pages -> Custom domain, enter the domain and tick "Enforce HTTPS" once the certificate is issued.

## Before publishing

- The page links to `github.com/AhmedDakhli`, which currently shows the profile name "Mostafa Ali". Fix the GitHub profile name first.
- The CV PDF is not on the site. If a downloadable CV is wanted, add `cv.pdf` here and a link in the Contact section.
