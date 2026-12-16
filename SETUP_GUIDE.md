# GitHub Profile README — Setup Guide

This guide explains how to enable the **contribution snake animation** and configure the profile README for your repository.

---

## Quick Start

1. **Copy the files** from this output folder to your profile repository (`Saranesh543/Saranesh543`):
   - `README.md` → repository root
   - `.github/workflows/snake.yml` → `.github/workflows/`

2. **Enable GitHub Actions** in your profile repository:
   - Go to **Settings → Actions → General**
   - Under "Workflow permissions", select **"Read and write permissions"**
   - Check **"Allow GitHub Actions to create and approve pull requests"**
   - Save

3. **Create the `output` branch** (the workflow will create it automatically on first run):
   ```bash
   git checkout --orphan output
   git rm -rf .
   echo "# Output branch for snake SVG" > README.md
   git add README.md
   git commit -m "chore: initialize output branch"
   git push origin output
   ```

4. **Trigger the workflow manually** (first run):
   - Go to **Actions → Generate Contribution Snake**
   - Click **Run workflow** → **Run workflow**

5. **Wait for completion** (1-2 minutes), then refresh your profile README.

---

## How It Works

### The Workflow (`.github/workflows/snake.yml`)

| Component | Purpose |
|-----------|---------|
| `Platane/snk@v3` | Generates animated SVG from your contribution data |
| `crazy-max/ghaction-github-pages@v4` | Pushes SVG to the `output` branch |
| `schedule: cron: '0 0 * * *'` | Runs daily at midnight UTC |
| `workflow_dispatch` | Allows manual trigger from Actions tab |
| Custom palette | Matches your profile theme (graphite, forest green, warm ivory, copper) |

### The SVG Reference in README

```markdown
![GitHub Contribution Snake Animation](https://raw.githubusercontent.com/Saranesh543/Saranesh543/output/github-contribution-grid-snake.svg)
```

- Points to the `output` branch (not `main`)
- Updates automatically after each workflow run
- GitHub's CDN caches it — may take a few minutes to reflect

---

## Customization

### Change Colors

Edit the `palette` section in `.github/workflows/snake.yml`:

```yaml
palette: |
  #1a1f1e  # background (graphite/charcoal)
  #2d3a2d  # level 0 (dark sage)
  #4a6b4a  # level 1 (muted forest green)
  #6b8e5c  # level 2 (forest green accent)
  #8db97a  # level 3 (lighter sage)
  #b8e0a3  # level 4 (bright sage)
  #f0ebdd  # text/accent (warm ivory)
```

### Change Schedule

Modify the cron expression in `on.schedule`:

```yaml
# Every 6 hours
- cron: '0 */6 * * *'

# Every Monday at 9 AM UTC
- cron: '0 9 * * 1'
```

### Add Dark Mode Variant

The workflow already generates both:
- `github-contribution-grid-snake.svg` (light/default palette)
- `github-contribution-grid-snake-dark.svg` (github-dark palette)

To use dark mode in README:
```markdown
![Snake](https://raw.githubusercontent.com/Saranesh543/Saranesh543/output/github-contribution-grid-snake-dark.svg)
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| **Workflow fails with "permission denied"** | Ensure workflow permissions are set to "Read and write" in Settings → Actions → General |
| **Snake doesn't appear** | Wait 2-3 minutes after workflow completes (CDN cache). Verify `output` branch exists and contains the SVG. |
| **SVG is blank/empty** | Check workflow logs — `Platane/snk` needs public contribution data. Private contributions only work if you own the repo. |
| **Colors look wrong** | Verify the `palette` values in snake.yml. Hex colors must be valid. |
| **Workflow doesn't run on schedule** | GitHub Actions schedule can be delayed. Use manual dispatch for immediate updates. |

---

## File Structure

```
Saranesh543/
├── README.md                      # Main profile README
├── SETUP_GUIDE.md                 # This file
└── .github/
    └── workflows/
        └── snake.yml              # Contribution snake workflow
```

---

## Verification Checklist

After setup, verify:

- [ ] Profile README renders without broken images
- [ ] Contribution snake SVG loads and animates
- [ ] GitHub stats cards display correctly
- [ ] Contribution streak shows
- [ ] Activity graph renders
- [ ] All project links work
- [ ] Social links navigate correctly
- [ ] Workflow runs successfully (check Actions tab)
- [ ] `output` branch exists with SVG files

---

## Need Help?

- **GitHub Actions docs**: https://docs.github.com/en/actions
- **Platane/snk options**: https://github.com/Platane/snk
- **GitHub Pages action**: https://github.com/crazy-max/ghaction-github-pages

---

*Generated as part of the professional GitHub profile README setup.*