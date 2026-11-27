# TRC Precision LLC website

Static website for www.trcprecisionllc.com, hosted free on GitHub Pages.

## Photos

All photos are already in the `images` folder, cropped, cleaned up and sized for the web:

- `hero-5axis-fixture.jpg`: home page banner
- `housing.jpg`, `pocketed-arm.jpg` (mountain bike rear swing arm), `clevis-brackets.jpg`, `brass-turned.jpg`: Recent Work gallery (also used on Services, About and Contact)
- `logo.jpg`: header logo

To swap a photo, upload a new file with the same name.

## Going live

1. Upload everything here (including the `images` folder) to a new public GitHub repository, for example `trc-precision-website`.
2. In the repo, go to Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", then pick the `main` branch and the `/ (root)` folder. Click Save.
3. Your preview address will be https://YOUR-USERNAME.github.io/trc-precision-website/
4. When the site looks right, set the domain's DNS:
   - A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - CNAME record for `www`: YOUR-USERNAME.github.io
5. Back in Settings > Pages, enter `www.trcprecisionllc.com` as the custom domain. Check "Enforce HTTPS" once it's available.
6. After the site loads at your domain, cancel Squarespace and turn off auto-renew.

The `CNAME` file in this folder tells GitHub which domain the site uses. Don't delete it.
