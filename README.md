# Crow's Nest Tiki

Website for Crow's Nest Tiki, a space pirate rooftop bar in San Francisco. Danger Zone plays when you order a Jet Pilot. Walk the plank. Drink from pistols.

**Live:** [https://crowsnesttiki.com](https://crowsnesttiki.com)

## Local preview

This is a static site. There is no install step and no build. Netlify publishes the repository root (`publish = "."` in `netlify.toml`).

From the project directory:

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

Any other static file server works the same way. Edit `index.html` and refresh.

## Deploy

Push to the branch Netlify is watching. The publish directory and response headers live in `netlify.toml`.
