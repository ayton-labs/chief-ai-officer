# Chief AI Officer — deploy

Static site, no build step, no dependencies. `index.html` references everything under `assets/` by relative path.

## Get it live (2 minutes)

1. Unzip this folder somewhere, or use it as-is.
2. Push it to a new GitHub repo:
   ```
   cd deploy_full
   git init
   git add .
   git commit -m "Chief AI Officer: launch build"
   git branch -M main
   git remote add origin https://github.com/<your-username>/chief-ai-officer.git
   git push -u origin main
   ```
   (Create the empty repo on GitHub first via github.com/new, no README/license, then paste its URL into the `git remote add` line above.)
3. In Vercel: **Add New → Project → Import Git Repository**, pick the repo you just pushed. Framework preset: **Other**. No build command, no output directory override needed, it's flat static files. Deploy.
4. You'll get a `*.vercel.app` URL immediately. Add a custom domain later if you want one.

## Updating it later

Any time you want to change a card, an ending, the branding, whatever: edit the files in this folder (or ask me to), then:
```
git add .
git commit -m "update"
git push
```
Vercel auto-deploys on every push to `main`. No redeploy step needed, no size limits, no re-uploading.
