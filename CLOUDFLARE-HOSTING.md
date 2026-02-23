# Host 50 Best Prompts on Cloudflare (Free)

You can host this app on **Cloudflare Pages** for free and use your Cloudflare domain. Two ways to deploy:

---

## Option 1: Direct upload (no Git, ~2 minutes)

1. **Go to Cloudflare Dashboard**  
   [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.

2. **Create the project**  
   - Project name: e.g. `50bestprompts` (this becomes `50bestprompts.pages.dev`).  
   - Click **Create project**.

3. **Upload the folder**  
   - Drag and drop the **entire `50BestPrompts` folder** (the one that contains `index.html` and `50bestprompts.html`), **or**  
   - Upload a **ZIP** of that folder (create ZIP of `50BestPrompts` and upload the ZIP).  
   - Click **Deploy site**.

4. **Add your custom domain**  
   - After deploy, open the project → **Custom domains** → **Set up a custom domain**.  
   - Enter a subdomain, e.g. `prompts.yourdomain.com` (or `yourdomain.com` if you want the main site here).  
   - Click **Continue**; Cloudflare will add the DNS record and SSL.  
   - Your site will be live at e.g. `https://prompts.yourdomain.com`.

**URLs after deploy:**  
- `https://50bestprompts.pages.dev` (or whatever project name you chose)  
- `https://prompts.yourdomain.com` (after you add the custom domain)

---

## Option 2: Deploy with Wrangler CLI (good for updates)

1. **Install Node.js** (if needed): [nodejs.org](https://nodejs.org)

2. **Deploy from the project folder** (one-time setup + deploy):

   ```bash
   cd /Users/navinnaik/Documents/Agent/50BestPrompts
   npx wrangler pages project create 50bestprompts
   npx wrangler pages deploy . --project-name=50bestprompts
   ```

   When prompted, log in to Cloudflare in the browser.

3. **Add custom domain** (same as Option 1):  
   Dashboard → **Workers & Pages** → your project → **Custom domains** → add `prompts.yourdomain.com` (or your choice).

4. **Redeploy after changes**:

   ```bash
   cd /Users/navinnaik/Documents/Agent/50BestPrompts
   npx wrangler pages deploy . --project-name=50bestprompts
   ```

---

## Summary

| What              | Where / How                    |
|-------------------|---------------------------------|
| Free hosting      | Cloudflare Pages               |
| Your domain       | Add under **Custom domains**   |
| Root URL          | Use `index.html` (already added)|
| HTTPS             | Automatic (Cloudflare)         |

No server, no cost. After the first deploy, use **Direct upload** (upload the folder again) or **Wrangler** (`npx wrangler pages deploy .`) to push updates.
