# Velvet Touch

This project is a static site for Velvet Touch, offering nail services and chicken pie orders.

## Deploying to GitHub

1. Create a new GitHub repository.
2. In your project folder, run:

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

3. Enable GitHub Pages:
   - Go to `Settings` > `Pages`
   - Set source to `main` branch and `/root`
   - Save

4. The published URL will be shown in the Pages section.

## Optional GitHub Actions deployment

This repo includes a workflow to publish the site automatically to the `gh-pages` branch on each push to `main`.
If you prefer that flow, enable GitHub Pages from the `gh-pages` branch.
