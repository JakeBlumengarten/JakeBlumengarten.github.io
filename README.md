# Jake Blumengarten — Personal Portfolio Site

Personal portfolio and analytics showcase built on Jekyll/Academic Pages, hosted at [JakeBlumengarten.github.io](https://JakeBlumengarten.github.io).

---

## Local Development

### First-Time Setup

Make sure you have Ruby and Bundler installed, then install dependencies:

```bash
bundle install
```

### Run the Local Dev Server

```bash
bundle exec jekyll serve
```

Then open your browser to: [http://localhost:4000](http://localhost:4000)

The site will auto-rebuild when you save changes. If you edit `_config.yml`, restart the server.

### Useful Flags

```bash
# Run with live reload (auto-refreshes browser on changes)
bundle exec jekyll serve -l

# Run on a specific port if 4000 is in use
bundle exec jekyll serve --port 4001
```

---

## Making Updates

- **Bio / sidebar info** → `_config.yml`
- **About page** → `_pages/about.md`
- **Resume** → `_pages/resume.md`
- **Portfolio cards** → `_portfolio/`
- **Colors / styling** → `_sass/custom.scss`
- **PDFs and files** → `files/` (accessible at `/files/filename.pdf`)
- **Images** → `images/`

---

## Deploy

Push to `master` — GitHub Pages builds and deploys automatically within ~1-2 minutes.

```bash
git add .
git commit -m "your message"
git push
```
