# ClearLedger AI — Vercel Deployment Package

This folder is ready to upload to GitHub and deploy directly on Vercel with zero coding required.

## What's Inside
- `index.html` — Full ClearLedger AI web app (Add Expense + Analyse Month dashboard) with your webhook URLs pre-configured:
  - Transaction Webhook: `https://stimuli-empty-squeeze.ngrok-free.dev/webhook/clearledger-transaction`
  - Analysis Webhook: `https://stimuli-empty-squeeze.ngrok-free.dev/webhook/clearledger-analysis`
- `package.json` — Standard project manifest (`vite` build/dev scripts)
- `vercel.json` — Clean routing rule for Vercel
- `.gitignore` — Excludes `node_modules` and `dist`

## How to Put It Live on Vercel (No Coding Needed)
1. **Unzip** this package on your computer so you have a clean `clearledger-vercel` folder.
2. **Create a GitHub repository** (e.g. `clearledger-ai`) and upload these files (`index.html`, `package.json`, `vercel.json`, `.gitignore`, `README.md`) into the repository.
3. **Import into Vercel**:
   - Log in to [vercel.com](https://vercel.com), click **Add New... → Project**, and select your `clearledger-ai` GitHub repository.
   - Leave the default settings as they are and click **Deploy**.
4. **Keep n8n + ngrok running**:
   - Make sure both ClearLedger AI workflows in **n8n** are toggled **Active**.
   - Keep your **ngrok** tunnel open while testing live requests from the Vercel URL.
5. **Lock down Webhook CORS (recommended after first test)**:
   - In both n8n **Webhook** nodes, set **Allowed Origins** to your live Vercel URL (`https://your-project-name.vercel.app`).
