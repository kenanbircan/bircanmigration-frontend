Bircan Migration Render Static Frontend

Files:
- index.html -> Subclass 482 assessment page
- success.html -> Stripe success page
- cancel.html -> Stripe cancel page
- render.yaml -> Render blueprint

Deploy on Render:
1. Create a new GitHub repo and upload these files.
2. In Render, choose New + > Blueprint.
3. Connect the repo.
4. Render will deploy the static site using render.yaml.
5. After deploy, copy the static site URL.
6. In your backend env vars, set:
   FRONTEND_URL=<your Render static site URL>
7. Redeploy the backend so Stripe success/cancel URLs point to the static site.

Important:
- This frontend talks directly to https://bircan-migration-backend.onrender.com
- Hosting it on Render Static bypasses your current website host's ModSecurity rules.
