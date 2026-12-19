# OBParks Hub — Interactive UI Mockup (`projects.obparks.org`)

Interactive 3-portal UI prototype for Oak Brook Park District staff, departments, and managers:

- **Team Portal (`/portal`)**: Simple view showing only the tickets a staff member opened, with status cards (`Not Started`, `In Progress`, `Completed`, `Overdue`), required field validation, and file uploads.
- **Department Dashboard (`/dept/<name>`)**: Isolated per-department queue, project tasks, and overdue alerts.
- **Manager View (`/manager`)**: Cross-department `PINK 5K` roll-up, department hierarchy, and simulated Outlook email log.
- **Theme & Colors**: Live 2-color gradient presets, custom color pickers, `Soft / Bold / Flat` card styles, and `Light / Dark / Auto` surface modes.

## Publish to GitHub Pages (Free, ~2 minutes)

1. **Create a new repository on GitHub** (e.g., `obparks-hub-preview`).
2. **Upload `index.html`** (via GitHub's **Add file -> Upload files** button or `git push`).
3. **Turn on GitHub Pages**:
   - Go to **Settings -> Pages**
   - Under **Build and deployment**, select **Deploy from a branch**
   - Choose **`main`** and **`/ (root)`**, then click **Save**
4. GitHub will give you a live link (`https://<your-username>.github.io/obparks-hub-preview/`) you can share with your team to test on desktop or mobile and vote on colors and layout.

> **Privacy Note:** Public GitHub Pages sites are publicly reachable. This preview contains only sample/mock data—when building the real internal app (`projects.obparks.org`), host on Azure with Microsoft Entra ID SSO so only `@obparks.org` staff can access it.
