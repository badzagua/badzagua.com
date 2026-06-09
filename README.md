# badzagua.com

Personal website for **Zurabi Badzagua** — Senior DevOps / Cloud Engineer.

Static site: plain HTML, CSS, and a tiny bit of vanilla JavaScript. No backend, no
build step, no tracking, no external services beyond Google Fonts.

## Project structure

```
.
├── index.html      # Page content + meta
├── styles.css      # Dark theme, layout, typography
├── script.js       # Footer year + active nav highlight
├── CNAME           # Custom domain for GitHub Pages
└── README.md
```

## Local preview

Any static server works. Two easy options:

```bash
# Python 3
python3 -m http.server 8080

# Node (if you have it)
npx serve .
```

Open http://localhost:8080.

## Deploy to GitHub Pages

1. Create a new public repository on GitHub, e.g. `badzagua.com` (any name works).
2. Push these files to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin git@github.com:<your-username>/<repo>.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages**.
   - **Source:** *Deploy from a branch*
   - **Branch:** `main` / `/ (root)`
   - Save. GitHub will publish the site within a minute.

GitHub will give you a `https://<your-username>.github.io/<repo>/` URL.

## Connect the custom domain `badzagua.com`

The repository already contains a `CNAME` file with `badzagua.com`, which tells
GitHub Pages to serve the site on that domain.

### 1. Configure DNS at your domain registrar

Create the following records for `badzagua.com`:

**Apex domain (`badzagua.com`) — four A records pointing to GitHub Pages:**

| Type | Host | Value           |
|------|------|-----------------|
| A    | @    | 185.199.108.153 |
| A    | @    | 185.199.109.153 |
| A    | @    | 185.199.110.153 |
| A    | @    | 185.199.111.153 |

*(Optional but recommended)* AAAA records for IPv6:

| Type | Host | Value                      |
|------|------|----------------------------|
| AAAA | @    | 2606:50c0:8000::153        |
| AAAA | @    | 2606:50c0:8001::153        |
| AAAA | @    | 2606:50c0:8002::153        |
| AAAA | @    | 2606:50c0:8003::153        |

**`www` subdomain — CNAME to your GitHub Pages site:**

| Type  | Host | Value                              |
|-------|------|------------------------------------|
| CNAME | www  | `<your-username>.github.io.`       |

### 2. Configure the domain on GitHub

- **Settings → Pages → Custom domain:** enter `badzagua.com` and save.
- Wait for the DNS check to pass (can take a few minutes to a few hours).
- Enable **Enforce HTTPS** once the certificate is issued.

After propagation, the site is live at https://badzagua.com.

## Editing content

All copy lives in `index.html`. Styling lives in `styles.css`. Update the social
links (LinkedIn, GitHub) in the hero CTA buttons to your real profile URLs before
publishing.

## License

Personal site — content © Zurabi Badzagua. Code is free to reuse as a template.
