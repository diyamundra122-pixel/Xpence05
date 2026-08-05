# Deploy Xpense on Vercel

## Files to upload

Upload the contents of this folder to the root of your GitHub repository:

- `index.html` - the app's page structure
- `app.js` - expense tracking, analytics, filters, storage, CSV, and interactions
- `styles.css` - desktop and mobile styling
- `chart.umd.min.js` - bundled Chart.js library
- `xpense-logo.png` - Xpense logo
- `vercel.json` - Vercel configuration
- `README.md` - project and local-testing notes
- `VERCEL_DEPLOY.md` - this deployment guide

Do not upload the ZIP file into the repository. Extract it first and upload the files themselves.

## Option A: Deploy through GitHub

1. Sign in to GitHub.
2. Select **New repository**.
3. Give it a name such as `xpense-app`.
4. Choose **Public** or **Private**. Vercel supports either option.
5. Select **Create repository**.
6. Choose **uploading an existing file**.
7. Drag every file listed above into the upload area.
8. Select **Commit changes**.
9. Sign in to Vercel using the GitHub account that owns the repository.
10. From the Vercel dashboard, select **Add New → Project**.
11. Find the `xpense-app` repository and select **Import**.
12. Set **Framework Preset** to **Other** if Vercel does not select it automatically.
13. Leave **Root Directory** as the repository root.
14. Leave **Build Command** empty.
15. Leave **Output Directory** empty.
16. No environment variables are required.
17. Select **Deploy**.
18. Wait for Vercel to display the successful deployment screen.
19. Open the generated `vercel.app` URL and test Dashboard, History, Analytics, and Setup.

## Updating the deployed app later

Edit or replace files in the same GitHub repository and commit the changes. Vercel will automatically create a new deployment.

## Option B: Deploy without GitHub

1. Extract the ZIP package.
2. Install the Vercel CLI if it is not already installed.
3. Open a terminal in the extracted `xpense-upgraded` folder.
4. Run `vercel` and follow the prompts.
5. Run `vercel --prod` when you are ready to publish the production version.

The GitHub method is recommended because it makes later updates easier.

## Important data note

Xpense stores financial records in the visitor's browser using localStorage. Records from the previous Netlify domain will not automatically appear on the new Vercel domain. Export expenses as CSV from the old app and import the CSV into the Vercel deployment when migration is needed.
