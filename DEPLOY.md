# Deploy to Cloudflare Pages & Connect Custom Domain

This portfolio is 100% static HTML, CSS, and JavaScript — no build step (`npm run build`) required.

---

## 1. Prepare Your Images & Personal Info
1. Add your images inside the `assets/` folder using these exact names:
   - `assets/avatar.jpg` (your portrait)
   - `assets/project-1.jpg` (Project 1 screenshot)
   - `assets/project-2.jpg` (Project 2 screenshot)
   - `assets/project-3.jpg` (Project 3 screenshot)
   - `assets/og-image.jpg` (optional social preview image)
2. In `index.html`, update:
   - Your real email address (`danghuuhieu.ai@example.com` appears twice: in `#emailLink` and `#copyEmailBtn`).
   - Your GitHub, LinkedIn, and X/Twitter links in the `#contact` section.

---

## 2. Deploy to Cloudflare Pages

### Option A: Deploy via GitHub (Recommended — Auto-Deploys on Every Push)
1. Push this folder to a GitHub (or GitLab) repository:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
2. Log in to the **Cloudflare Dashboard** (`dash.cloudflare.com`).
3. In the left sidebar, go to **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
4. Authorize GitHub and select your portfolio repository.
5. Configure the build settings:
   - **Project name:** `danghuuhieu-portfolio` (gives you `danghuuhieu-portfolio.pages.dev`)
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/` *(or leave blank / `.` if prompted; in Cloudflare Pages UI, `/` or empty deploys the root folder)*
6. Click **Save and Deploy**. Your site will be live in ~30 seconds at `https://<project-name>.pages.dev`.

### Option B: Direct Upload (No Git Required)
1. In Cloudflare Dashboard, go to **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Name your project, drag and drop the entire `portfolio` folder (or a `.zip` of its contents, with `index.html` at the top level), and click **Deploy site**.

---

## 3. Add Your Custom Domain on Cloudflare Pages
1. Open your deployed project in **Cloudflare Dashboard → Workers & Pages → <your-project>**.
2. Go to the **Custom domains** tab → click **Set up a custom domain**.
3. Enter your domain (e.g., `danghuuhieu.com` or `www.danghuuhieu.com`) and click **Continue**.
4. **If your domain's DNS is already on Cloudflare:**
   - Cloudflare automatically creates the `CNAME` record pointing to `<project-name>.pages.dev` and provisions an SSL/TLS certificate. Click **Activate domain**.
5. **If your domain is at another registrar (Namecheap, GoDaddy, Porkbun, etc.):**
   - **Recommended:** Add the domain as a site in Cloudflare (Free plan) and update your registrar's **Nameservers** to the two Cloudflare nameservers shown, *or*
   - Add a `CNAME` record at your registrar pointing `@` (if CNAME flattening is supported) or `www` → `<your-project>.pages.dev`.
6. Wait a few minutes for DNS propagation & SSL certificate issuance (`Active` status).
7. Optional: Add `www.yourdomain.com` as a second custom domain or set up a Redirect Rule in Cloudflare so `www` redirects cleanly to your apex domain (or vice versa).
