# Archive Information

- Archive: `ai-for-the-office-organized.zip`
- Files: 110
- Markdown documents: 84
- SVG illustrations: 7
- Mermaid diagram sources: 6
- CSV practice datasets: 8
- Repository workflow: `.github/workflows/extract-and-update.yml`

## ZIP layout

The archive opens directly at the repository root. It does **not** contain an extra enclosing `ai-for-the-office/` folder. The top-level folders are `docs/`, `examples/`, `diagrams/`, `references/` and `.github/`.

## Extracting

Upload the ZIP to the root of the target GitHub repository after adding the workflow under `.github/workflows/`. The workflow extracts files into their matching repository paths, preserving useful subfolders and updating files with the same paths. Upload one ZIP at a time.

Run `unzip -t ai-for-the-office-organized.zip` to verify archive integrity after transfer.
