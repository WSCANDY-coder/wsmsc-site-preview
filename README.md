# WSMSC Temporary Redesign Preview

A self-contained, zero-dependency static HTML preview of a modernized **Weston-super-Mare Swimming Club (`wsmsc.co.uk`)** homepage.

- Safe to host publicly on GitHub Pages without touching the live `wsmsc.co.uk` site or the `weston-sc-dashboard` app.
- Includes `<meta name="robots" content="noindex, nofollow">` so search engines will not index this temporary draft.
- Includes an interactive **Show GoMotion Admin Modules** toggle, working event filters, demo Attend/Decline & Volunteer Shift dialogs, and a **Committee Feedback Checklist** at the bottom.

## How to Host on Your GitHub Account (GitHub Pages)

### Easiest Way (New Dedicated Repo — Recommended)
1. Go to [github.com/new](https://github.com/new) and create a new **Public** repository (for example: `wsmsc-site-preview`).
2. Click **uploading an existing file** on the new repo page.
3. Drag and drop `index.html` from this folder (`wsmsc-preview/index.html`) and click **Commit changes**.
4. In the repo, go to **Settings → Pages**.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **`main`** and **`/ (root)`**, then click **Save**.
6. After ~1 minute, GitHub will show your live shareable preview link:
   `https://wscandy-coder.github.io/wsmsc-site-preview/`

### Previewing Locally First
Just double-click `index.html` in File Explorer to open it straight in your browser—no build tools or server required.
