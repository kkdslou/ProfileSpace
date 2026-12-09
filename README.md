# ProfileSpace

Free personal website builder with a responsive Bento layout.

## v0.1

- Visual editor with editable text and link cards, size and order controls.
- Dark/light themes, accent colors, desktop/mobile previews.
- Browser-local drafts and standalone HTML export.
- No accounts, backend, or hosted user profiles yet.

## Development

Serve the project with `python3 -m http.server 8000` and open http://localhost:8000.
No dependencies or build step are required.

## Deployment

In Settings → Pages, select GitHub Actions as the source. The workflow deploys on pushes to main and can also be run manually.

Drafts are not uploaded. Exported pages become public only if you publish them separately. Avoid publishing private personal information.

## Roadmap

Accounts, secure storage, publishing, drag-and-drop, additional block types, themes and accessibility improvements.
