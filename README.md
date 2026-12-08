# Project Piper — Media Hub v1

A responsive front-end prototype for a Discord community media library.

## Included in this preview
- Responsive desktop and mobile layout
- Home overview, photo gallery, video gallery, albums, favorites
- Search and category filters
- Media detail preview
- Local file selection, drag-and-drop, and browser preview

## Important: prototype limitations
This is a front-end prototype only. It does not yet provide:
- Discord OAuth / member-only access
- Shared uploads or permanent storage
- Role-based permissions
- A connection to Fairlady or Discord

Files selected in the Upload view remain in the current browser session and are not sent to a server. Demo gallery items are sample placeholders.

## Publish the prototype with GitHub Pages
1. Create a GitHub repository, for example `project-piper`.
2. Upload `index.html` to the repository root.
3. Open repository Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select `main` and `/ (root)`, then Save.
6. GitHub will provide the website URL after deployment.

## Planned next phase
Add a backend API with:
- Discord OAuth2 login
- Server membership verification
- Role/permission checks (for this project's chosen policy, all authenticated server members can view and upload)
- Secure media upload endpoint
- Persistent media metadata and album storage
- Object/file storage on the home server or NAS
- Fairlady bot notifications

Do not put Discord bot tokens, OAuth client secrets, or webhook tokens in this static website.
