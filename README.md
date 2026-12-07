# CVGM Fire Protection Product Manufacturing – Website

Static website for CVGM Fire Protection Product Manufacturing, Tuguegarao City.
No build step and no dependencies: everything is in `index.html`.

## Files
| File | Purpose |
|------|---------|
| `index.html` | The whole site (HTML, CSS, JavaScript and embedded photos) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `README.md` | This guide |

## Deploy on GitHub Pages (free)
1. Create a new GitHub repository, e.g. `cvgm-firepro`.
2. Upload `index.html`, `.nojekyll` and `README.md` to the `main` branch.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then **Save**.
4. After about a minute the site is live at `https://<your-username>.github.io/cvgm-firepro/`.

A custom domain can be added later under **Settings → Pages → Custom domain**.

## Common edits (inside `index.html`)
- **Products:** find `const DATA=` in the `<script>` section. Each product has a name, description, image key, and for extinguishers the content, fire classes and warranty.
- **Phone, email, addresses:** search for `0917 188 0117`, `cvgmfirepro@gmail.com` or `Sales office`.
- **Quote form email:** search for `mailto:cvgmfirepro@gmail.com`.
- **Colors:** change the variables at the top of the `<style>` block (`--red`, `--orange`, `--amber`, `--maroon`).
- **Partners, agents, certifications:** edit the `id="partners"` and `id="certifications"` sections.

## Photos
Photos are embedded in `index.html` as base64 (the `const IMG=` block) so the site works as a single file.
If you add many more photos, move them into an `images/` folder and point the `<img>` tags to them instead.

## Items to confirm
- Facebook page link and the email that receives quote requests.
- BPS license number format (`1527` / `2456` or `Q-1527` / `Q-2456`).
- Whether the ISO 9001:2008 badge should still be shown.
- "Since 1986" versus "34 years in the industry".
