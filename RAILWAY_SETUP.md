# Deploy to Railway

1. Make a GitHub repo and upload everything in this folder (there is no .env on purpose).
2. railway.com -> New Project -> Deploy from GitHub repo -> pick the repo. It builds from the Dockerfile.
3. Open the service -> Variables -> RAW Editor -> paste the contents of RAILWAY_VARIABLES.txt
   and replace the two PASTE_YOUR_NEW... values with your new Discord token and Roblox key. Save/Deploy.
4. Deployments -> View Logs. You should see:
   [residency] running for group 336493483
5. STOP the copy running on your PC, or both will process the same join requests.
