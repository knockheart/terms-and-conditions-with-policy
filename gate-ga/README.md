# Gate-GA website

This folder contains the public introduction page, privacy policy, and terms for the Gate-GA Android application.

## Pages

- `index.html` — app introduction and feature overview
- `privacy-policy.html` — privacy policy
- `terms-and-conditions.html` — terms and conditions
- `styles.css` — shared responsive styling

## Publish with GitHub Pages

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)` only if publishing the repository root. For this subfolder site, use a GitHub Actions workflow that uploads the `gate-ga/` directory as the Pages artifact.
4. After deployment, the expected pages are:
   - `https://knockheart.github.io/terms-and-conditions-with-policy/gate-ga/`
   - `https://knockheart.github.io/terms-and-conditions-with-policy/gate-ga/privacy-policy.html`
   - `https://knockheart.github.io/terms-and-conditions-with-policy/gate-ga/terms-and-conditions.html`

These URLs become live only after Pages is configured and a deployment succeeds.

## Maintenance

Review the policy whenever the app adds network access, analytics, advertising, accounts, cloud sync, or third-party SDKs. Keep the published policy aligned with the exact Play Store release build.