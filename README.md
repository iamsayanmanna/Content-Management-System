# Content Management System (CMS)

A modern, blog-focused content management platform built to simplify the creation, organization, and publishing of digital content. The project is being developed with a focus on a clean user experience, structured content workflows, and a foundation that can grow into a general-purpose CMS.

<p align="center">
  <strong>Stage 1: Blog-focused CMS Foundation</strong><br />
  <em>Stage 1 completed · Stage 2 planned</em>
</p>

---

## Overview

The **Content Management System (CMS)** provides an organized workspace for authors to manage blog content through an intuitive interface. It brings essential publishing tasks together—from drafting and editing articles to managing publication status and discovering content.

The current release establishes the blog-management foundation. Future development is planned to expand the platform toward reusable pages, media management, and broader website-content capabilities.

## Features

- **Author Authentication & Dashboard** — A dedicated area for authors to access and manage their content.
- **Blog Post Management** — Create, edit, and delete blog articles.
- **Draft & Published Workflow** — Manage content before and after publication.
- **Article Discovery** — Search articles and browse content by category.
- **Responsive Interface** — A user-friendly layout designed to work across common screen sizes.
- **Structured Content Experience** — Organized article presentation and management for a blog-focused workflow.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript, HTML, CSS |
| Backend | PHP |
| Database | MySQL |
| Database Administration | phpMyAdmin |
| Local Development | XAMPP, Node.js, npm |
| Version Control | Git, GitHub |

## Project Structure

```text
Content-Management-System/
├── backend/          # PHP backend and server-side resources
├── docs/             # Project documentation
├── frontend/         # React + Vite application
├── .gitignore
├── LICENSE
└── PROJECT_PLAN.md
```

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- [Node.js and npm](https://nodejs.org/)
- [XAMPP](https://www.apachefriends.org/) (Apache and MySQL)
- [Git](https://git-scm.com/)

### 1. Clone the repository

```bash
git clone https://github.com/iamsayanmanna/Content-Management-System.git
cd Content-Management-System
```

### 2. Set up the frontend

```bash
cd frontend
npm install
npm run dev
```

Vite will display the local development URL in the terminal.

### 3. Start the backend environment

1. Open XAMPP and start **Apache** and **MySQL**.
2. Ensure the project is available through your local Apache environment.
3. Configure the database connection using the project's backend configuration.
4. Create and configure the required MySQL database before testing backend-dependent features.

> **Note:** Database setup details may evolve during development. Refer to the project configuration and documentation for the latest local setup requirements. Never commit passwords, private credentials, or environment-specific secrets.

## Screenshots

Screenshots and interface previews will be added here as the project documentation is expanded.

<!-- Add screenshots here when ready. -->

## Development Roadmap

### Stage 1 — Blog-focused CMS Foundation
- [x] Establish the project structure and frontend foundation
- [x] Build the blog-focused user interface
- [x] Implement core article-management workflow
- [x] Add search and category-based browsing
- [x] Refine the responsive content experience

### Stage 2 — General-purpose CMS *(Planned)*
- [ ] Custom website pages
- [ ] Media library
- [ ] Reusable content blocks
- [ ] Navigation and menu management
- [ ] Extensible content types and workflow improvements

The roadmap is iterative. Planned features will be marked complete only after implementation and testing.

## Project Information

- **Project:** Content Management System (CMS)
- **Project Type:** Academic Software Project
- **Team Size:** 2 Members
- **Department:** Bachelor of Computer Applications (BCA)
- **Institution:** Bhawanipur Global Campus
- **Repository:** [iamsayanmanna/Content-Management-System](https://github.com/iamsayanmanna/Content-Management-System)

## Contributing

This project is currently being developed as an academic team project. Suggestions, issue reports, and constructive feedback are welcome through GitHub Issues.

## License

This repository includes a [LICENSE](LICENSE) file. Please review it for the applicable terms.

---

<p align="center">
  <em>Built as a learning-driven software project, with a focus on maintainability, usability, and continuous improvement.</em>
</p>
