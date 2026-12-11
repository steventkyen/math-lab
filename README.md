# Math Lab · multiple question banks

Math Lab is a static iPad-friendly practice app. Its starter banks contain 100 original Grade 7 proportional relationships and percentages questions and 15 original Percent Challenge questions. They are independent of Amplify and IXL.

## Publish the update to your existing GitHub Pages site

In your `steventkyen/math-lab` repository, upload these four files from this package to the **same root folder** as your existing `index.html`: `index.html`, `sw.js`, `banks.json`, and `bank-percent-challenge.json`. Replace the first two existing files and commit all four. Keep your existing `bank.json`, `manifest.webmanifest`, and icons. The new `banks.json` lists both bank files. Open the site in Safari after GitHub Pages deploys, then reopen your Home Screen app. The new service worker uses version `math-lab-github-v6`.

For a new repository, upload all files in this package (not the ZIP itself) to the root and publish GitHub Pages from the `main` branch and `/(root)`.

## Choose or add a bank

Use the **Question bank** dropdown above **Choose a topic** to switch banks. Your practice progress is stored separately for each bank in this browser on this device. The Practice page shows answers checked, first-try accuracy, and a missed-question log with your last wrong answer, the correct answer, and a Practice again button. Wrong answers remain in the log even after a later correct attempt. Reset progress clears counts and the missed log for the selected bank after confirmation. The existing 100-question bank uses its original progress storage, so updating the app should keep that progress. Answers and scores are not sent to GitHub or shared with another device.

To add another bank from the iPad, open **Question bank → Add bank from JSON**, choose a bank file, and name it. You can edit and practice it immediately on that iPad. To make it available on other devices, tap **Export selected bank** and **Export banks.json**, then upload both downloaded files to the GitHub repository root and commit. Each published bank has its own JSON filename and entry in `banks.json`. Tap **Check for updates** on other devices after deployment. Locally edited questions are not published until you export and commit them.

To update questions in an existing bank, select it, edit questions, tap **Export selected bank**, and replace that bank's JSON file in the repository. If a browser upload does not replace the file, use GitHub's file editor to replace its contents and commit. The app checks the published bank on launch when there are no local edits. **Check for updates** warns before replacing local edits.

A bank JSON file needs an object with a nonempty `questions` array. Each question requires a unique string `id`, string `topic`, string `prompt`, numeric `answer`, and string `explanation`; optional `unit` and `display_answer` control display. The app accepts decimal and fractional answers within 0.011. A catalog entry in `banks.json` has an `id`, display `title`, and root-level JSON `file`. Avoid student names and personal information: GitHub Pages publishes these files publicly.

The first bank is embedded in the app so it can open offline before the external JSON files load. Other banks work offline on a device after they have been opened successfully at least once; their content is then stored in that browser. Clearing Safari site data removes local edits and progress.
