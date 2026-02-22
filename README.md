# New Project

This folder contains a simple two-file static site:

- `index.html`
- `style.css`

Preview locally:

```bash
cd "c:\website\new project"
python -m http.server 8000
# open http://localhost:8000
```

To publish on GitHub Pages:
1. Create a new GitHub repo (name it `new-project` or similar).
2. Push this folder to that repo.
3. Enable GitHub Pages in repo settings (choose `main` branch / root).
4. The public URL will be `https://<your-username>.github.io/<repo-name>` after publishing.

If you'd like, I can prepare a `git` commit or a GitHub Actions workflow — tell me your GitHub username or provide permission and I'll set it up.
