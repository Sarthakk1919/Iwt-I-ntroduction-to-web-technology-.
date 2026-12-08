# Experiment 22: Static Website Deployment using GitHub Pages

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To prepare a tested static website repository and deploy it publicly on the web using GitHub and GitHub Pages.

---

## 2. Viva & Conceptual Questions

### Q1. Why must the primary homepage file be named index.html when deploying to GitHub Pages?
**Answer:** Web servers and static hosting platforms like GitHub Pages automatically look for index.html as the default entry-point document when a user visits the root repository URL.

### Q2. What are the core steps to deploy a static website on GitHub Pages?
**Answer:** 1) Create a public GitHub repository; 2) Commit and push index.html along with all relative CSS/image assets to the main branch; 3) Open Repository Settings > Pages, select the main branch and /(root) folder, and save to generate the live https://<username>.github.io/<repo>/ URL.

### Q3. Why should relative file paths be used instead of local Windows paths (like C:\Users\...) before deployment?
**Answer:** Local drive paths exist only on the developer's computer and will fail with 404 errors once hosted on a Linux-based web server; relative paths resolve accurately relative to the repository root.

### Q4. What types of websites can be hosted on GitHub Pages?
**Answer:** GitHub Pages hosts static websites composed of HTML, CSS, client-side JavaScript, and static media assets; it does not execute server-side runtimes like PHP, Python, or Node.js backends.

---

## 3. Key Learnings & Professional Takeaways

- Learned the end-to-end workflow of version-controlling a frontend project with Git/GitHub and publishing it live via GitHub Pages.
- Understood repository structure conventions (root index.html and relative asset paths) required for cloud static hosting.
- Verified live HTTPS deployment and tested public accessibility across devices.
