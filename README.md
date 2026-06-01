# RepoCard

**Generate beautiful, shareable cards for any GitHub repository.**

Paste a GitHub repo URL, get a clean visual card with stars, forks, language, license, and description. Copy the embed HTML to use anywhere.

## Why This Tool

GitHub repositories are easy to link to, but hard to **showcase**. A plain URL doesn't tell the story. RepoCard turns any public repo into a polished card you can embed in blog posts, documentation, project galleries, or social media.

## How to Use

1. Open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge).
2. Paste a GitHub repository URL (e.g., `https://github.com/gradence100/linkweave`).
3. Click **Generate Card**.
4. See the card with repo name, description, stars, forks, open issues, language, license, topics, and last update date.
5. Copy the embed HTML from the text area below the card.

No server, no build step, no dependencies — works from `file://` or any static server.

## Features

- **Live GitHub API integration** — fetches real-time repo data
- **Beautiful card design** — clean, modern layout with gradient header
- **Key metrics at a glance** — stars, forks, open issues, language
- **License & topic tags** — auto-detected from repo metadata
- **Embed HTML** — ready-to-use snippet for any web page
- **Zero dependencies** — single HTML file, pure browser JavaScript
- **Offline-friendly fallback** — works from local file system

## Example

Paste `https://github.com/gradence100/linkweave` → get a card showing:
- Repo name and owner
- Description: "Cross-repository reference mapper for multi-repo GitHub ecosystems"
- Stats: stars, forks, open issues, language (Python)
- Tags: MIT license, topics
- Last updated date

## Project Structure

```
repocard/
  index.html    # Single-page application (all HTML, CSS, JS inline)
  README.md     # This file
  LICENSE       # MIT
```

## Requirements

A modern web browser with JavaScript enabled and internet access for the GitHub API.

## License

MIT
