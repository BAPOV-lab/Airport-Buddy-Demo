# Publishing the Prototype on Netlify

Netlify gives the prototype a public link (ending in `netlify.app`) that anyone can open without logging in. Menu names below are from memory and may differ slightly.

## Option A: drag and drop (fastest)
1. Unzip `Airport-Buddy-Netlify-Site.zip` into a folder.
2. Open app.netlify.com/drop and log in.
3. Drag the folder onto the page.
4. Copy the link Netlify shows (for example `https://random-name.netlify.app`).
5. Optional: in Site configuration, change the site name to something like `airport-buddy-lalit`.

## Option B: connect this GitHub repository (updates automatically)
1. In Netlify, choose Add new site, then Import an existing project, then GitHub.
2. Pick this repository.
3. Leave the build command empty. The publish directory is read from `netlify.toml` at the repository root (`04-Product-Prototype/app`).
4. Deploy. Each time you update the repo, Netlify redeploys.

## After deploying
- Replace `https://YOUR-SITE-NAME.netlify.app` in the main README, [05-Blueprint](../05-Blueprint/BP_Blueprint-Input_v0.1.md) and [04 README](README.md).
- Open the link in a private window and run the [usage scenarios](SCN_Usage-Scenarios_v1.0.md).
- Do not put confidential data in the repository or the site. All data is simulated.
