# Harsh Verma | QA Engineer Portfolio

A responsive personal portfolio showcasing my professional QA experience, technical projects, automation skills and testing services.

## Live website

**Expected URL:** [harshverma002.github.io](https://harshverma002.github.io/) (available after successful GitHub Pages deployment).

## About me

Quality Analyst with professional experience at Webkul Software Pvt. Ltd. (May 2025 – October 2026), specializing in manual and automation testing of web and mobile applications, REST API testing and database validation.

## Featured projects

| Project | Type | Technologies |
| --- | --- | --- |
| [OrangeHRM Automation Framework](https://github.com/harshverma002/orangeHRM-playwright-automation-script) | Technical assignment | Playwright, JavaScript, Page Object Model |
| ESSMAK | Professional project at Webkul | Playwright, Postman, SQL |
| Eltijarah | Professional project at Webkul | CS-Cart, API and database testing |
| Café Management System | Academic project | Java, JavaFX, MySQL |

The OrangeHRM repository documents a controlled run of six passing tests. This portfolio does not independently execute those tests. Professional projects are employment experience, not freelance engagements.

## Website features

- Responsive layout for desktop and mobile
- Dark navy theme with blue accents
- Project case studies, professional experience and technical skills
- QA services and links to public GitHub work
- Static HTML and CSS; no dependencies, backend or build step

## Project structure

```text
qa-portfolio/
├── index.html    # Website content
├── style.css     # Styling and responsive layout
└── README.md     # Documentation and deployment guide
```

## Run locally

Open `index.html` in your browser, or open the folder in VS Code and use the Live Server extension.

## Deploy using GitHub Pages

1. Create a public GitHub repository named `harshverma002.github.io`. Leave README, license and .gitignore initialization disabled if using the commands below.
2. Open a terminal in the extracted `qa-portfolio` folder. Ensure `index.html` and `style.css` are at the repository root.
3. Run:

```bash
git init
git add .
git commit -m "Initial QA portfolio website"
git branch -M main
git remote add origin https://github.com/harshverma002/harshverma002.github.io.git
git push -u origin main
```

If the repository is already connected to GitHub, skip initialization and remote setup and use the update commands below instead.

4. In the GitHub repository, open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then click **Save**.
7. Monitor the deployment in the **Actions** tab. Once successful, open the URL shown in **Settings → Pages** and enable HTTPS if necessary.

Official guide: [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

## Update the website

Edit `index.html` to change content or add projects. Edit `style.css` to change the appearance. Preview locally, then push your changes:

```bash
git add .
git commit -m "Update QA portfolio"
git push origin main
```

GitHub Pages will redeploy after the push if branch deployment is enabled.

## Publishing notes

- Confirm permission to publicly name previous employer projects; never publish confidential client data.
- Keep the site focused on showcasing professional experience and technical work, in accordance with GitHub Pages usage limits.
- No personal phone number, email address or unverified Upwork link is included. Follow Upwork communication rules when sharing the portfolio.

## Author

**Harsh Verma — QA Engineer** | [GitHub profile](https://github.com/harshverma002)
