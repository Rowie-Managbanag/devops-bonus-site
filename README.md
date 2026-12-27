# DevOps Bonus Challenge — Automated CI/CD with GitHub Pages

A simple static web application configured with a **Continuous Integration / Continuous Deployment (CI/CD)** pipeline using **GitHub Actions** and hosted on **GitHub Pages**.

## Live Demo
🔗 **[View Live Website](https://rowie-managbanag.github.io/devops-bonus-site/)**

---

## How the CI/CD Pipeline Works

Whenever code is pushed to the `main` branch, GitHub Actions automatically runs the workflow defined in `.github/workflows/deploy.yml`:

1. **Checkout Code (`actions/checkout@v4`)**  
   Pulls the latest version of the repository onto an `ubuntu-latest` runner.
2. **Upload Build Artifact (`actions/upload-pages-artifact@v3`)**  
   Packages the static site files (`index.html` and assets) so they are ready for hosting.
3. **Deploy to GitHub Pages (`actions/deploy-pages@v4`)**  
   Runs only after the build job succeeds (`needs: build`) and publishes the artifact directly to GitHub Pages.

> **Why this matters:** Any update pushed to `main` is automatically verified and published without manual uploads, ensuring the live site always matches the repository.

---

## Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yml   # GitHub Actions CI/CD workflow
├── index.html           # Main static webpage
└── README.md            # Project documentation
