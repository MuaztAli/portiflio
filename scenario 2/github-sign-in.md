# How to Sign In to GitHub from the Command Line

Follow these 3 steps to push your repository safely:

### Step 1: Create a Personal Access Token (PAT) on GitHub
Go to **GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token**. Check the **`repo`** box and copy the token.
* *Why this is needed:* GitHub does not accept your regular account password over HTTPS. A token acts as a safer, revocable key.

### Step 2: Run `git push` in your terminal
Run `git push -u origin main`. When Git Credential Manager pops up on Windows, choose the **Token** (or Browser) option and paste your token.
* *Why this is needed:* Git needs to prove you own the repository before letting you upload files.

### Step 3: Let Git Credential Manager save it
Once sign-in succeeds, Windows saves the token safely so future pushes work without re-typing it.
* *Why this is needed:* It keeps your workflow fast and prevents you from having to paste your token into every command.

> **Security Note:** Never write a real token inside your code, Markdown files, or screenshots. If a token is ever shared by mistake, delete it immediately on GitHub.