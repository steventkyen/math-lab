# Math Lab · GitHub Pages setup

Math Lab is original Grade 7 practice on proportional relationships and percentages. It is independent of Amplify and IXL. This package contains 100 starter questions. Progress stays in Safari on each iPad.

## Publish the app

1. Extract `Math-Lab-iPad-App.zip`. The files inside must be uploaded **individually**, not as the ZIP.
2. Sign in to [GitHub](https://github.com). Click **+ → New repository**. Name it `math-lab`, select **Public** (required for GitHub Free Pages), and choose **Add a README file** so GitHub creates the `main` branch. Click **Create repository**.
3. In the repository choose **Add file → Upload files**. Upload these six files from the extracted ZIP **at the repository root**: `index.html`, `bank.json`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, and `icon-512.png`. You may upload this README too. Commit the changes. Do not upload the ZIP as the website.
4. Open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, branch **main**, folder **/(root)**, then **Save**. Return to **Settings → Pages** for the published HTTPS URL after deployment.
5. Open the published URL in Safari on your iPad Air. Tap **Share → Add to Home Screen**. Open Math Lab from the Home Screen. After a first successful visit, the app shell and built-in starter bank can work offline. Updating from GitHub requires internet.

If you used the suggested repository name, the URL is usually `https://YOUR-USERNAME.github.io/math-lab/`, but use the exact URL GitHub shows under Pages. The repository files and bank are public; do not put student names or private data in the question bank.

## Update the bank

In Math Lab open **Question bank**, edit or add questions, then tap **Export bank.json**. Save the downloaded file. In your GitHub repository, upload that `bank.json` to the root to replace the earlier one and commit. If the web upload does not replace the existing file, open the existing `bank.json`, click the pencil icon, replace its text with the exported JSON, and commit. On the iPad, open Math Lab and tap **Question bank → Check for updates** to load the published version. The app also checks on launch if you have no unsynced local edits.

You may instead edit `bank.json` directly in GitHub's web editor: open the file, click the pencil icon, edit, and commit. Keep valid JSON. The app checks its schema before using an update; an invalid file leaves the previous bank on that iPad.

Changes made inside Math Lab stay on the current iPad until you export and commit them to GitHub. Exporting alone does not publish them. **Check for updates** warns before discarding local edits. Clearing Safari website data clears local edits and practice progress.

## Bank format

The top-level JSON object has a `questions` array. Each item requires a unique string `id`, string `topic`, string `prompt`, numeric `answer`, and string `explanation`. Optional `unit`, `difficulty`, and `display_answer` improve display. Answers accept decimals and fractions, with a 0.011 numeric tolerance. Keep the published filename exactly `bank.json`.

This app is a static site: it does not require a server, paid hosting, GitHub token in the browser, or a separate Google Drive connection. It does not send student answers or scores to GitHub, and progress does not sync across iPads.
