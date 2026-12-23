# Portfolio website

A one-page portfolio for Nur Alisa Maisara. It is plain HTML, so it needs no install and no build step.

## 1. Fill in your links (3 minutes)

Open `index.html` in Notepad or VS Code and search for `EDIT THESE LINES ONLY`. Fill in:

- `github`: your GitHub username
- `linkedin`: your full LinkedIn profile URL
- `resume`: `resume.pdf` (copy your resume PDF into this folder and name it `resume.pdf`)
- `repos`: the repository name of each project (kokotrack, lumena, klezcar, chatbot, plant, heart), **only after that repo is public**. Leave it as `""` and the button stays hidden.

## 2. Check it on your computer

Double-click `index.html`. It opens in your browser.

## 3. Publish it free with GitHub Pages

1. In GitHub, create a **public** repository named exactly `YOUR-USERNAME.github.io` (replace with your real username).
2. In GitHub Desktop, clone it, then copy everything from this folder (`index.html`, `assets`, `README.md`, `resume.pdf`) into the cloned folder.
3. Commit, then click **Push origin**.
4. Wait about 2 minutes, then open `https://YOUR-USERNAME.github.io`.

If the page does not appear: repository **Settings → Pages → Branch: main, folder: / (root) → Save**.

## Before you share the link

- The GRADWISE images come from your team's report. Tell your teammates you are using them.
- Wait to publish GRADWISE results until after MDIT announces them, if the rules ask for it.
- No phone number, address, matric number or student data is on the page. Keep it that way.
- Keep KokoTrack's repository private until you have removed passwords and API keys from the code.

## Adding a project screenshot later

Put the image in `assets/`, then in the project's card change the `<div class="media tile">` block to:

```html
<div class="media"><img class="main" src="assets/your-image.png" alt="Describe what the image shows" loading="lazy"></div>
```

## Certificates (badges)
1. Open `index.html` in a text editor and find `const CERTS`.
2. One line per certificate: `name`, `issuer`, `date` (use "In progress" for unfinished ones), `url` (the verify link from Coursera or Credly) and `badge`.
3. For a badge picture, download the badge image from Coursera or Credly, save it in `assets/badges/` and write its path, e.g. `"assets/badges/ibm-ai.png"`. With `badge: ""` a plain letter box is shown.
4. Only list a certificate you have really completed, with its verify link. Delete the sample line.

## KokoTrack demo accounts
The KokoTrack card says demo accounts are available on request. Do not write usernames or passwords on this public page. Send them to a recruiter in a message when they ask.

## Your photo
Save a portrait as `assets/profile.jpg` (portrait orientation, about 800 x 1000 pixels, under 300 KB). Until the file exists, the page shows your initials in its place.

## Project details
All project text is in the `PROJECTS` list near the bottom of `index.html`. Each project has: overview, what it does, what I built, how it works, technologies, screenshots and an optional note. Add screenshots by copying a line in `shots` and putting the image in `assets/`. Each project also has its own link, for example `yoursite/#kokotrack`, which you can use in LinkedIn Featured.

## Profile photo
Save your photo as `assets/profile.jpg` (a portrait, about 800 x 1000 pixels, under 300 KB). Until the file exists, the page shows your initials instead.

## Credly badges
1. In `CONFIG`, set `credly` to your public Credly profile link.
2. Option A (official widget): open a badge on Credly, click Share, then Embed. Copy the long ID that follows `data-share-badge-id=` and paste it as `credlyId` in `CERTS`.
3. Option B (your own card): save the badge picture in `assets/badges/` and set `badge` and `url`.

## Project details
Every project's text (overview, features, what I built, facts) is in the `PROJECTS` list near the bottom of `index.html`. Add what you learned in `learned: ["..."]` and it shows up on its own.

## Where the project screenshots came from
Lumena, KLezcar and Heart Disease images were taken from your own user manual and reports (sample data only). KokoTrack's landing and scoring pages were captured from the running code. KokoTrack's logged-in pages are not included: add screenshots as `assets/kokotrack-*.png` and list them in `PROJECTS`.
