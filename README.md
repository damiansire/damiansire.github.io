# damiansire.github.io

The user site of GitHub Pages for `damiansire`. It only has a `404.html`, which Pages serves for every
address of `damiansire.github.io` that no project page answers.

A renamed repo leaves its old Pages address dead: GitHub redirects the repo, not its site. The page
sends each old path to its new one, keeping the rest of the address (route, query and hash). If the old
project has a GoatCounter, it first counts the visit there, with the old path, to see how many still
arrive through old links:

| Old path                       | New path                      | Counted in                                | Since      |
| ------------------------------ | ----------------------------- | ----------------------------------------- | ---------- |
| `/angular-signals-playground/` | `/angular-signals-adventure/` | `angular-signals-playground.goatcounter.com` | 2026-12-21 |
| `/web-ar-hand-tracking/`       | `/vamoose/`                   | nowhere: that page counts nobody          | 2026-12-30 |

To add one, add a line to `mudados` in `404.html` and to this table.

This is used instead of a repo under the old name on purpose: as long as no repo takes the old name,
GitHub keeps redirecting the old repo URLs (code, commits, clones, forks).
