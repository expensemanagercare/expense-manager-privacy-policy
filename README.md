# Expense Manager — Public Privacy Policy Website

Static HTML5 + CSS3 website hosting the public Privacy Policy for the **Expense Manager** Android application.

> **Status:** Local files created. **Not yet published** to GitHub Pages.

## Files

- `index.html` — Semantic HTML5 Privacy Policy page containing the exact 14-section policy from `app/src/main/java/my/expense/go/feature/privacypolicy/PrivacyPolicyContent.kt`.
- `styles.css` — Responsive light/dark stylesheet with zero external dependencies, fonts, analytics, or cookies.
- `README.md` — Publishing instructions for GitHub Pages.

## How to Publish Using GitHub Pages

1. **Create a separate public GitHub repository**
   - Sign in to GitHub and click **New repository**.
   - Repository name: `expense-manager-privacy-policy`
   - Visibility: **Public** (required for free GitHub Pages hosting).
   - Do not add a license or `.gitignore` if you plan to upload these files directly.
   - Click **Create repository**.

2. **Upload the website files**
   - Inside the new repository, click **Add file → Upload files**.
   - Upload `index.html`, `styles.css`, and `README.md` directly into the **root** of the repository (do **not** wrap them inside a subfolder).
   - Commit the changes to the `main` branch.

3. **Enable GitHub Pages**
   - Open your repository's **Settings → Pages**.
   - Under **Build and deployment → Source**, select **Deploy from a branch**.
   - Under **Branch**, select:
     - Branch: `main`
     - Folder: `/ (root)`
   - Click **Save**.

4. **Obtain the published HTTPS URL**
   - Wait 1–3 minutes for GitHub Pages to finish building.
   - Refresh **Settings → Pages** to view your live HTTPS URL.
   - **Example URL pattern** *(placeholder only — replace `<your-github-username>` with your real GitHub username)*:
     ```
     https://<your-github-username>.github.io/expense-manager-privacy-policy/
     ```

5. **Verify public access**
   - Open the published HTTPS URL in a private/incognito browser window (not signed into GitHub).
   - Confirm:
     - The page loads over HTTPS with no login prompt.
     - All 14 sections render cleanly on desktop and mobile.
     - The `expensemanager.care@gmail.com` links open an email client (`mailto:`).
     - The Google and Firebase privacy links open properly.

6. **Optional: Add the canonical URL after publishing**
   - Once your live GitHub Pages URL is confirmed, add this tag inside `<head>` in `index.html`:
     ```html
     <link rel="canonical" href="https://<your-github-username>.github.io/expense-manager-privacy-policy/">
     ```

7. **Use the live URL in Google Play Console**
   - Submit the confirmed public HTTPS URL in **Google Play Console → App content → Privacy policy**.
