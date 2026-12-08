
## Johnny Decimal

JD ID: **61.13 Site source code** in Saul's system. Vault context: `~/sync/orac/60-69 Writing/61 saulhoward.com/61.05 AI.md` (falls back to `~/sync/orac/00-09 System/00 System management/00.05 AI.md`). Index of all repos: `00.14 Code repositories.md`.

## Build

Nix pins every dependency. `flake.lock` pins nixpkgs and uv2nix, and `uv.lock` pins the Python packages. Run these commands from the repo root.

- `nix run .` prints the Makefile help.
- `nix run . -- publish` builds the site into `output/`.
- `nix run . -- github` publishes the site and pushes the `gh-pages` branch.
- For development, run `nix develop`, then `uv sync` and `uv run make devserver`.
- To update one Python package, run `uv lock --upgrade-package <name>`. To update nixpkgs and uv2nix, run `nix flake update`.
