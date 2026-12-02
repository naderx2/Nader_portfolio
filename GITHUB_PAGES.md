# GitHub Pages — naderx2/Nader_portfolio

## Your URLs (project site)

| Language | URL |
|----------|-----|
| English | https://naderx2.github.io/Nader_portfolio/ |
| French | https://naderx2.github.io/Nader_portfolio/fr.html |

## One-time setup on GitHub

1. Open https://github.com/naderx2/Nader_portfolio  
2. **Settings** → **Pages**  
3. Under **Build and deployment** → **Source**: **Deploy from a branch**  
4. **Branch**: `main` (or `master`) · **Folder**: `/ (root)` → **Save**  
5. Wait 1–3 minutes. Refresh **Pages** — you should see the green URL above.

## Push this folder to GitHub

From PowerShell:

```powershell
cd C:\Users\nmathlouthi\Downloads\portfolio-site
git init
git add index.html fr.html assets .nojekyll README.md GITHUB_PAGES.md
git commit -m "docs: add portfolio site (EN/FR, dark theme)"
git branch -M main
git remote add origin https://github.com/naderx2/Nader_portfolio.git
git push -u origin main
```

If the remote already has commits (e.g. a README created on GitHub):

```powershell
git pull origin main --rebase
git push -u origin main
```

Or merge:

```powershell
git pull origin main --allow-unrelated-histories
git push -u origin main
```

**Authentication:** GitHub will ask you to sign in (browser or Personal Access Token).  
Create a token: GitHub → **Settings** → **Developer settings** → **Personal access tokens** → scope **`repo`**.

## Upload without Git (alternative)

1. Repo → **Add file** → **Upload files**  
2. Drag in: `index.html`, `fr.html`, `assets/` (both files), `.nojekyll`  
3. Commit to `main`  
4. Enable **Pages** as above.

## After publish — checklist

- [ ] https://naderx2.github.io/Nader_portfolio/ loads with dark theme and photo  
- [ ] **FR** link opens `fr.html`  
- [ ] **Download CV** works  
- [ ] Add English URL to [LinkedIn](https://linkedin.com/in/mathlouthi-nader-07465a1a0)

## Optional: user site instead

If you later create **`naderx2.github.io`** repo and move these files there, the site would be at https://naderx2.github.io/ (no `/Nader_portfolio` path). This project repo is fine as-is.