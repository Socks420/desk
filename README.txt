Publishing Hutchinson Desk on GitHub Pages
1. On GitHub, make a NEW repository, for example "desk". Keep it separate from your website's repository.
2. Add file > Upload files. Upload everything inside the zip (not the zip itself). Commit.
3. Settings > Pages > Source "Deploy from a branch", branch main, folder / (root). Save.
4. Recommended: give it its own subdomain, such as desk.hutchinsonlighting.com. In your domain provider's DNS add a CNAME record: name "desk", value YOURGITHUBNAME.github.io. Then enter the subdomain under Settings > Pages > Custom domain and turn on Enforce HTTPS.
   Do this BEFORE adding data. Data is tied to the web address, so changing it later means export and restore.
5. Open the address on your phone. iPhone: Safari > Share > Add to Home Screen. Android: Chrome menu > Install app or Add to Home screen.
6. Open it from the new icon, then Home > Restore, and pick your backup file.

The code is public if the repository is public. Your data is not in it. Never upload a backup file to the repository.
Export a backup regularly.

