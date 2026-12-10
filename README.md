# Adithyan Menon T — Portfolio

Personal portfolio website of **Adithyan Menon T**, a full stack developer based in Bengaluru (Java, Spring Boot, React, MySQL).

**Live site:** https://adithyan204.github.io/portfolio/

## What's inside

| File | What it is |
|------|------------|
| `index.html` | The whole website: HTML, CSS and JavaScript in one file |
| `me.webp` | Portrait used in the hero section (background removed) |
| `resume.pdf` | Resume behind the "Download resume" buttons |

Built by hand with HTML and CSS. It uses a dark gradient background and liquid-glass panels, with smooth scroll and hover transitions. The layout works on phones and desktops. There's no build step and nothing to install.

## Sections

- **Hero:** name, intro, resume download, portrait
- **Projects:** Novis (featured), Savor, CarePass, Travalouge, media company page, course registration form
- **Experience:** Tap Academy, Robomatiic, IPCS Global
- **Skills:** interface, server, database, AI, tools
- **Education and certifications**
- **Contact:** resume, email, LinkedIn, GitHub, phone

## Editing contact links

Open `index.html` and scroll to the `ME` block near the bottom:

```js
const ME = {
  email: 'adithyanmenont@gmail.com',
  phone: '+91 99954 97541',
  linkedin: 'https://www.linkedin.com/in/adithyanmenont/',
  github: 'https://github.com/Adithyan204',
  resume: 'resume.pdf',
  savorDemo: ''   // add a link here later and a "Watch demo" button appears
};
```

Leave a field empty and its button disappears.

To update the resume, replace `resume.pdf` with the new file. Keep the same name.

## Preview locally

Open `index.html` in a browser. In VS Code you can also install the **Live Server** extension, then right-click `index.html` and choose **Open with Live Server**.

## Publish with VS Code and GitHub Pages

### 1. Open the folder in VS Code
**File → Open Folder… → Desktop → A Personal Portfolio**

### 2. Connect it to your existing `portfolio` repo
Open the terminal in VS Code (**Terminal → New Terminal**) and run:

```bash
git init
git branch -M main
git remote add origin https://github.com/Adithyan204/portfolio.git
git fetch origin
git reset --soft origin/main
git add .
git commit -m "Redesign portfolio: dark glass theme, Novis project, resume"
git push -u origin main
```

`git reset --soft origin/main` puts your new files on top of the repo's history, so you don't need a force push. If VS Code asks you to sign in to GitHub, allow it.

> **Using a brand-new repo instead?** Create an empty repo on GitHub (no README), then run:
> ```bash
> git init && git branch -M main
> git add . && git commit -m "First version of portfolio"
> git remote add origin https://github.com/Adithyan204/<repo-name>.git
> git push -u origin main
> ```

### 3. Turn on GitHub Pages
On GitHub, open the repo, then go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.

After about a minute, the site is live at `https://adithyan204.github.io/<repo-name>/`.

### Making changes later
Edit the files, then in the VS Code **Source Control** tab (Ctrl/Cmd + Shift + G), write a message, click **Commit**, then **Sync Changes**. GitHub Pages updates on its own.
