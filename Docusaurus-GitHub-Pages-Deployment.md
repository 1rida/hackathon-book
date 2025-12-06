# Docusaurus Deployment to GitHub Pages

This guide outlines the steps to set up and deploy a Docusaurus project to GitHub Pages, including project initialization, configuration, build process, and an automated GitHub Actions workflow.

## 1. Project Initialization

If you don't have an existing Docusaurus project, you can create a new one using the following command:

```bash
npx create-docusaurus@latest my-website classic
cd my-website
```

Replace `my-website` with your desired project name.

## 2. Configuration (`docusaurus.config.js`)

Modify your `docusaurus.config.js` file to include parameters essential for GitHub Pages deployment. You'll typically find this file in the root of your Docusaurus project.

Key parameters to update:

-   `baseUrl`: Set this to `/your-repo-name/`. This is crucial if your project is hosted at `https://<username>.github.io/<your-repo-name>/`. If it's hosted at `https://<username>.github.io/`, then `baseUrl` should be `/`.
-   `projectName`: The name of your GitHub repository.
-   `organizationName`: Your GitHub username or organization name.
-   `deploymentBranch`: The branch where your built Docusaurus site will be pushed (e.g., `gh-pages`).

Here's an example of the relevant section in `docusaurus.config.js`:

```javascript
// docusaurus.config.js
export default {
  title: 'My Site',
  tagline: 'Dinosaurs are cool',
  url: 'https://<YOUR_GITHUB_USERNAME>.github.io', // Your GitHub Pages URL
  baseUrl: '/<YOUR_REPO_NAME>/', // Base URL for your project
  organizationName: '<YOUR_GITHUB_USERNAME>', // Usually your GitHub org/user name.
  projectName: '<YOUR_REPO_NAME>', // Usually your repo name.
  deploymentBranch: 'gh-pages', // The branch to deploy to GitHub Pages
  // ... other configurations
};
```

**Important:** Replace `<YOUR_GITHUB_USERNAME>` and `<YOUR_REPO_NAME>` with your actual GitHub username and repository name.

## 3. Build Process

To build your Docusaurus site for deployment, navigate to your project's root directory and run:

```bash
npm run build
```

This command will create a `build` directory in your project's root, containing all the static assets for your website.

## 4. GitHub Actions Workflow

Automate the build and deployment process using GitHub Actions. Create a file named `deploy.yml` inside the `.github/workflows/` directory in your project.

Here's a sample `deploy.yml` file:

```yaml
name: Deploy Docusaurus to GitHub Pages

on:
  push:
    branches:
      - master # Or your default branch like 'main'

jobs:
  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 18
          cache: npm

      - name: Install dependencies
        run: npm install

      - name: Build Docusaurus website
        run: npm run build

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./build
          publish_branch: gh-pages # The branch to deploy to
          # If you are deploying to a custom domain, uncomment the following line
          # cname: example.com
```

### `GITHUB_TOKEN`

The `github_token: ${{ secrets.GITHUB_TOKEN }}` line uses a default GitHub token provided by GitHub Actions for authentication. You typically don't need to configure this secret manually unless you require elevated permissions or are deploying to a different repository.

With this workflow, every push to your `master` (or specified default) branch will automatically build your Docusaurus site and deploy it to the `gh-pages` branch, making it accessible via GitHub Pages.