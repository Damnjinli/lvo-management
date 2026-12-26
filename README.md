# LVO-GT Management Fee Portal

## ដាក់លើអ៊ីនធឺណិតឱ្យអ្នកផ្សេងមើលបាន (GitHub Pages, free)
1. Create a free account at github.com. Click **New repository** → name it `lvo-management` → **Public** → Create.
2. Click **uploading an existing file**. Drag in everything from this folder (`index.html`, `.nojekyll`, `tools`, `README.md`). Click **Commit changes**.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main, folder: / (root) → Save.**
4. After 1–2 minutes the link appears: `https://damnjinli.github.io/lvo-management/` — send it to everyone.

## ចែករំលែកទិន្នន័យ (one-click publish)
One time only, make a token so the website can save the data file for you:
1. GitHub → your profile picture → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Repository access: **Only select repositories** → `lvo-management`. Permissions → Repository permissions → **Contents: Read and write**. Generate, then copy the token.
3. Open your website, log in as **admin**, import the Excel files, open **Publish data to the website**.
4. Step 1: type both passwords. Step 2: user name, repository name, token, branch `main` → **Save**. Step 3: **Publish**.
5. Wait 1–2 minutes. Everyone who logs in again sees the new data. Repeat step 3–4 (Steps 1 and 3 only) whenever the data changes.

If publishing fails, use **Download file only**, then in GitHub press **Add file → Upload files** and drop `lvo-shared-data.json` into the main folder.

## Security (please read)
* The repository is public, so anyone can download `lvo-shared-data.json`. It is encrypted, but a short number password such as nine digits can be guessed by software. **Before publishing real owner data, change both passwords to 12+ characters** (words and numbers). Use `tools/make-password-hash.html`, copy the new line into `ACC` in `index.html`, and also change the two user names inside the publish code if you rename them.
* The GitHub token is saved only in the admin's browser. Give it only the Contents permission on this one repository. If a computer is lost, delete the token on GitHub.
* Never upload the Excel files. `.gitignore` already blocks `*.xlsx`.
* Passwords typed in chat or messages should be treated as used up. Change them.

## Edit in Visual Studio Code
1. Install VS Code and Git. In VS Code press `Ctrl+Shift+P` → **Git: Clone** → paste your repository link.
2. Edit `index.html`. Install the **Live Server** extension to preview (right-click `index.html` → Open with Live Server).
3. Left bar **Source Control** → type a message → **Commit** → **Sync Changes**. The live site updates in 1–2 minutes.
