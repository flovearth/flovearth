# 👋 Hello, I'm Feyz Sari

**Cloud Platform & DevOps Engineer** with 6+ years of experience designing, building and running secure, reliable and cost-efficient platforms on AWS.

I engineer the platform underneath development teams so they can ship and operate their services without carrying the complexity of the infrastructure. My day-to-day work spans:

- **Infrastructure as code**: AWS designed and evolved with Terraform, across multiple accounts
- **Kubernetes platforms**: EKS, Helm and GitOps with Flux, zero-downtime deployments and platform migrations
- **Automation and CI/CD**: GitHub Actions, Jenkins, CircleCI, Bash and Python that remove repetitive work
- **Reliability, security and cost**: observability, incident response, security hardening and FinOps

🌐 **Website:** [phasezero.uk](https://www.phasezero.uk) · 💼 **LinkedIn:** [feyzsari](https://www.linkedin.com/in/feyzsari) · ✉️ **Email:** [info@phasezero.uk](mailto:info@phasezero.uk)

---

## Selected work

### 🌍 MHEWS: Multi-Hazard Early Warning System

**What it is:** a platform where authorities monitor hazards on a shared map, assess who and what is exposed, and coordinate warnings with authorised teams, from the first signal through to the situation report.

**The problem it solves:** droughts, floods, cyclones, landslides and epidemics are usually tracked in separate systems, which slows down decisions when time matters most. MHEWS brings monitoring, impact analysis, warnings and reporting for many hazards into one place, so agencies can act early and save lives. The project was delivered under the United Nations [SDG AI Lab](https://sdgailab.org/), initially for Turkiye and Madagascar.

**My contribution: DevOps Lead.** I was responsible for the infrastructure and operations that keep the service stable and reliable:

- Designed the infrastructure across **AWS and Oracle Cloud**
- Automated installation, so the platform can be set up consistently and with little effort
- Implemented monitoring and alerting
- Set up secrets management
- Installed and configured the databases
- Implemented backup and recovery
- Built containerised scheduled jobs with Docker

🔗 [Live service](https://www.mhews.org) · [UN project page](https://unaihub.aiforgood.itu.int/activity-details.html?id=1521)

### 📚 LearnOps: open-source learning platform

**What it is:** a modular platform for creating and serving learning material on any topic. Courses are written as MDX files, so anyone can add new content. Our implementation, built for the BKT community, offers free cloud and DevOps education in Turkish, with quizzes and progress tracking.

**The problem it solves:** people learning on their own often juggle several paid platforms to follow one development path. LearnOps keeps all resources in one place, lets learners set their own priorities and pace, and can be self-hosted locally or in the cloud. You could follow a Kubernetes course alongside guitar lessons in the same place.

**My contribution: project lead, from idea to delivery.** I led the team from the initial concept through to a working platform and owned the DevOps engineering:

- **Serverless architecture on Google Cloud:** Next.js frontend and FastAPI (Python) backend on Cloud Run (similar to AWS ECS/Fargate), with Cloud SQL (similar to Amazon RDS) as the database
- **Automation with GitHub Actions:**
  - Changelog: generates changelogs and releases
  - Linting and tests: for frontend and backend
  - Betterleaks: scans for exposed credentials and alerts when a secret is found
  - Content validation: lints and checks the syntax of course content
  - Content deployment: publishes new content to the database
  - Deployment: releases new versions of the frontend or backend

🔗 [Community repository](https://github.com/Bilgisayar-Kavramlari-Toplulugu/project-learnops) · [My repository](https://github.com/flovearth/75-project-learnops) · [Presentation](https://youtu.be/9n-aPxoCFho) · [Short demo](https://youtube.com/shorts/H6lw0xRJkxs)

### 🏛️ GitHub organisation as code

**What it is:** a Terraform-based way to manage an entire GitHub organisation (repositories, teams, members, access and security settings) from a single source of truth.

**The problem it solves:** as an organisation grows, repositories, teams and permissions multiply. Managing them by hand quickly becomes chaotic and error-prone, and it becomes hard to answer who can access what, or which guardrails apply where.

**What I built:**

- New repositories are created to a standard baseline: folder structure, README, `.gitignore`, licence, issue, bug-report, task and pull request templates, CODEOWNERS and security settings
- Team and user access to each repository, plus organisation-wide guardrails and security levels, are defined in code and reviewed like any other change
- GitHub Actions workflows run `terraform plan` on proposed changes and `terraform apply` at organisation level
- A nightly apply enforces the standards and reverts manual changes made outside the code

🔗 [Repository](https://github.com/flovearth/74-github-infra) · [In use by the BKT community](https://github.com/Bilgisayar-Kavramlari-Toplulugu/github-infra)

### 🖥️ Windows servers on AWS for online sellers

**What it is:** Terraform that provisions Windows servers in a chosen AWS region for Amazon, Etsy and eBay sellers.

**The problem it solves:** marketplaces expect sellers to manage their accounts from the country they sell in. This project lets a seller create a workspace in any region with little effort, without running servers around the clock.

**What I built:** the infrastructure is defined entirely in Terraform:

- **Auto-stop:** servers shut down based on usage, to reduce cost
- **One-link start:** servers can be started without signing in to the AWS Console
- **Elastic IP:** every connection uses the same IP address

🔗 [Repository](https://github.com/flovearth/project-two)

### 🔁 Jenkins backup and disaster recovery

**What it is:** a working solution and an accompanying series of articles on backing up, restoring and recovering Jenkins.

**The problem it solves:** a failed Jenkins server can stop every pipeline that depends on it. This project backs up Jenkins data automatically and rebuilds a working Jenkins on AWS from the latest backup with a single trigger.

**What I built:**

- **Backups:** four approaches compared: a Jenkins job, Duplicati, S3 sync and a Bash script
- **Recovery infrastructure:** Terraform provisions a new Jenkins server in a disaster
- **Restore:** with Duplicati or a Bash script
- **Automation:** one-trigger recovery with GitHub Actions or Bitbucket Pipelines

🔗 [Repository](https://github.com/flovearth/22_jenkins-disaster-recovery)

### 🍪 Cookie Rejector Pruva: Chrome extension

**What it is:** an open-source Chrome (Manifest V3) extension that automatically rejects non-essential cookies on cookie consent banners.

**The problem it solves:** many consent banners make "Accept all" the easiest choice, while rejecting tracking takes extra clicks on every site. Many people end up accepting tracking they did not want. The extension makes the privacy-friendly choice the default.

**What I built:**

- **Automatic rejection** across major consent platforms (OneTrust, Cookiebot, Didomi, Sourcepoint, Usercentrics and others), inside iframes and shadow DOM, with retries for banners that load late
- **"Manage preferences" handling:** switches off analytics, marketing and advertising categories when there is no reject button
- **Safety guardrails:** only acts in a cookie or consent context, never clicks sign-in, checkout or payment buttons or external links, and caps its attempts per page
- **Privacy by design:** no network requests, no remote code and no analytics; settings and counters stay in Chrome's own storage
- English and Turkish wording, plus a popup with an on/off switch, mode selection and statistics

🔗 [Repository](https://github.com/flovearth/pruva-cookie-rejector)

### 🐳 Docker and Docker Compose installer

**What it is:** a ready-to-use Bash script that installs Docker and Docker Compose securely on Ubuntu virtual machines, bare-metal servers, cloud instances and development workstations.

**The problem it solves:** a repeatable, secure installation without working through the manual steps each time. It targets Ubuntu only: macOS and Windows are not supported, and Ubuntu derivatives such as Linux Mint are not officially supported by Docker.

🔗 [Repository](https://github.com/flovearth/install-docker-and-docker-compose)

---

## 📊 GitHub statistics: personal

![GitHub stats](https://github-readme-stats-fast.vercel.app/api?username=flovearth&show_icons=true&theme=radical)
![GitHub streak](https://github-readme-stats-fast.vercel.app/api/streak?username=flovearth&theme=radical)
![Top languages](https://github-readme-stats-fast.vercel.app/api/top-langs/?username=flovearth&layout=compact&theme=radical)

## 📊 GitHub statistics: work account (public activity only)

![GitHub stats](https://github-readme-stats-fast.vercel.app/api?username=feyzsari&show_icons=true&theme=radical)
![GitHub streak](https://github-readme-stats-fast.vercel.app/api/streak?username=feyzsari&theme=radical)
![Top languages](https://github-readme-stats-fast.vercel.app/api/top-langs/?username=feyzsari&layout=compact&theme=radical)
