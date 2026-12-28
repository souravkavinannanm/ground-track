# Ground track

A study and life tracker. It runs in the browser, works offline, and syncs through a private GitHub repository.

## 1. Put the site online (once, on the Mac)

1. Unzip the download. Create a free account at github.com.
2. Make a new repository named `ground-track`. Set it to **Public** (free GitHub Pages needs this). Only the site's code is in it, never your progress.
3. Choose **Add file > Upload files**. Drag in everything inside the unzipped folder, then **Commit changes**.
4. Open **Settings > Pages**. Under "Deploy from a branch" pick `main` and `/ (root)`, then **Save**.
5. After a minute or two the site is at `https://YOUR-USERNAME.github.io/ground-track/`.

## 2. Set up sync (once)

1. Make a second repository named `ground-track-data`. Set it to **Private** and tick "Add a README file".
2. Go to your profile picture > **Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token**.
3. Repository access: **Only select repositories**, then `ground-track-data`. Permissions: add **Contents**, set to **Read and write**. Choose the longest expiry you are comfortable with.
4. Copy the token. On the site open **Plan > Sync Mac and iPhone**, enter `YOUR-USERNAME/ground-track-data` and the token, then **Connect**.

Treat the token like a password. Never put it in a file, a message or a chat.

## 3. iPhone

1. Open the site in Safari. **Share > Add to Home Screen**.
2. Open it **from the new icon**, then connect sync there as in step 4 above. The icon keeps its own storage, separate from Safari.
3. If both devices use the same Apple Account, you can copy the token on the Mac and paste it on the iPhone.

## Mac

In Safari choose **File > Add to Dock**, then connect sync in the app that opens. Keys 1 to 4 switch sections and the arrow keys change the day.
