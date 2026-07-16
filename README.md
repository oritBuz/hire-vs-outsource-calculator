# Publishing the Calculator to Netlify via GitHub

Two solid paths depending on how much control you want. Pick one.

---

## Path 1: Drag-and-drop to Netlify (60 seconds, no GitHub)

Fastest if you just want a live URL to share today.

1. Go to https://app.netlify.com/drop
2. Drag `hire-vs-outsource-calculator.html` onto the page
3. Netlify gives you a random URL like `https://sparkly-tiramisu-a1b2c3.netlify.app`
4. Log in and claim the site to keep it, rename it, or add a custom domain

Downside: no version control, no easy way to update. Good for a quick test, less good as a permanent home.

---

## Path 2: GitHub + Netlify (recommended)

This gives you version control, a proper URL, and one-click updates whenever you edit the file. Setup is about 5 minutes.

### Step 1: Create the GitHub repo

1. Go to https://github.com/new
2. Repository name: `hire-vs-outsource-calculator` (or whatever you prefer)
3. Public or Private, your call. Netlify works with both.
4. Check "Add a README file"
5. Click "Create repository"

### Step 2: Upload the HTML file

Easiest way, no command line needed:

1. In your new repo, click "Add file" > "Upload files"
2. Drag `hire-vs-outsource-calculator.html` in
3. Rename it to `index.html` before committing (this makes Netlify serve it at the root URL automatically)
4. Scroll down, write a commit message like "Initial calculator", click "Commit changes"

### Step 3: Connect Netlify to the repo

1. Go to https://app.netlify.com
2. Click "Add new site" > "Import an existing project"
3. Choose "Deploy with GitHub"
4. Authorize Netlify if prompted
5. Pick the `hire-vs-outsource-calculator` repo
6. Build settings: leave everything blank. Build command: empty. Publish directory: empty (or `/`).
7. Click "Deploy site"

Netlify builds and deploys in about 30 seconds. You'll get a URL like `https://oritbuz-calculator.netlify.app`.

### Step 4: Rename and (optional) custom domain

1. In Netlify: Site configuration > Change site name. Pick something like `mrk-team-hiring-calc`.
2. For a custom domain like `calculator.mrk-team.com`: Domain management > Add a domain. Netlify walks you through the DNS records.

### Step 5: Updating the calculator later

Whenever you want to change the calculator:

1. Edit `index.html` directly in GitHub (pencil icon), or push a new version from your local machine
2. Commit the change
3. Netlify auto-deploys within a minute. Done.

---

## Embedding it on mrk-team.com

Once it's live at a Netlify URL, you can also embed it inside any page on your main site using an iframe:

```html
<iframe
  src="https://your-netlify-url.netlify.app"
  width="100%"
  height="1400"
  style="border:0;"
  title="Hire vs Outsource Calculator">
</iframe>
```

Adjust the height to fit the calculator. On mobile it will scroll internally.

---

## Which path to pick

- Just want to test it with one prospect this week: **Path 1 (drag-and-drop)**
- Want it as a permanent lead magnet on mrk-team.com: **Path 2 (GitHub + Netlify)**
