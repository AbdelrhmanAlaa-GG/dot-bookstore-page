**Author: Abdelrhman Alaa**

**Group: 1**

**Date: 02/01/2027**
## Part B
## 1. Today’s site what it has, and 3 problems from your audit
The current website is a simple static webpage built with HTML and CSS. It contains a heading, some text, and a button. It has a basic structure and limited functionality so, it needs the catalogue and the "Notify me" form created alongside with backend and database.
## 2. Lighthouse audit a table: category · score · top finding · fix
## 2. Lighthouse audit

| Category | Score | Top finding | Fix |
|---|---:|---|---|
| Performance | 100 | Fast loading | None |
| Accessibility | 100 | Nothing wrong with our colors | None |
| Best Practices | 96 | None | None |
| SEO | 90 | No meta data so it can't be found easily using search engine | Adding Meta data |


[View my Lighthouse audit report](abdelrhmanalaa-gg.github.io-20270102T031521.html)
![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals 3 measurable goals, e.g. “Performance 90+ on Mobile”
1. Achieve a Performance score of 90 or higher on Mobile to make the website load faster.

2. Achieve an SEO score of 90 or higher to make the website easier for everyone to find.

3. Achieve a Best Practices score of 90 to improve website quality, security and reliability.

## 4. Proposed site pages and features: static or full-stack, and why
* About page (Static): Built with HTML and CSS to display information about the bookstore, its history and contact details.
* Catalogue (Full-stack): Displays books, prices and availability using an API to retrieve information from a database.
* Notify Me form (Full-stack): Allows visitors to submit their names and email addresses. The backend validates the information and stores it in a database so the bookstore can contact them when books become available.
## 5. Tools e.g. HTML/CSS, JavaScript, an API, a database, GitHub Pages
* HTML: Defines the structure and content of the website.
* CSS: Controls the design, layout and appearance.
* JavaScript: Adds interactivity and dynamic functionality.
* API: Connects the frontend to the backend and allows it to exchange data.
* Database: Stores book information, stock availability and customer notifications.
* Git: Tracks code changes and manages different branches.
* GitHub Pages: Hosts the static website and makes it accessible online.
## 6. Plan phases 1, 2, 3 with what ships in each
1. Phase 1 – About page: Build the static About page using HTML and CSS to provide visitors with basic information about Dot Bookstore.

2. Phase 2 – Catalogue: Build the book catalogue and connect it to an API and database so visitors can browse books, prices and availability.

3. Phase 3 – Notify Me form: Build the form and connect it to the backend to validate and store customer information.
## 7. How we work branches, pull requests, reviews, who merges
1. Technical Leader creates a repo for the project
2. Each developer creates a separate feature branch from the main branch to work on a specific task.
3. Developers save their changes using Git commits and push their branches to GitHub.
4. Each developer creates a Pull Request to propose merging their changes into the main branch.
5. After reviewing the code, suggest improvements and approve the changes.
6. After approval, the designated technical leader merges the Pull Request into the main branch.
## 8. Risks 2 risks and what you would do about each
1. Merge conflicts: Multiple developers may edit the same files, causing merge conflicts.the tech leader will review those before merging and decide which part should stay and which one will be deleted.
2. Unsafe changes in Pull Requests: A Pull Request may contain bugs or unwanted changes that could affect the main branch. The team will require code reviews and approval before merging any Pull Request.

## Part A answers your answers to questions 1, 2 and 3

*Q1: Explain or compare: a static site (HTML and CSS on GitHub Pages, like your lab page) or a full-stack web app (a front end, an API and a database). Which one fits each part of Dot Bookstore’s new site (the About page, the catalogue, the Notify me form), and why?*

A: Static pages content is written in HTML and styled with CSS and it doesn’t need backend or database. A Full-stack has Frontend (what visitors see), API/backend (Processes request and applies business logic) and Database (Stores and retrieves information).

About page → static site → Fixed information

Catalogue  → Full-stack → Dynamic book and stock information from database

Notify me form → Full-stack → Needs data processing and storage

*Q2:Spot the problem: a Lighthouse run (Mobile) on the old site gives Performance 38 (Largest Contentful Paint 7.8 s, a 2.4 MB hero photo), Accessibility 72 (light grey text on white; book covers with no alt text), Best Practices 75 (the page loads over http://) and SEO 80 (no meta description). Pick the three most important problems, say who each one hurts, and how you would fix it.*

A:The website's Performance score is low because the large hero image takes too long to load, so we can compress it or replace it with a smaller image. Accessibility needs improvement because the light grey text is difficult to read against the white background, so we should use darker text with better color contrast. Best Practices needs improvement because the website uses the insecure HTTP protocol. We can fix this by switching to HTTPS, which encrypts the data exchanged between the website and its visitors.

*Q3: Plan: what would the team build first, second and third, and why in that order? Say how the team uses Git and GitHub (branches, pull requests and reviews) so that several developers can work on the site without losing each other’s work.*

1. creating the About page because it is simple static page doesn’t need any backend
2. creating the catalogue so visitors can browse books and check their availability
3. creating the Notify Me form, which needs backend and database functionality to collect and store customer information and update the books availability

* Git and Github: The technical lead of the project should create a new repo then add developers as collaborators. Every feature should have its own branch after working on it developers should push it to their Github and create a pull request for code review. After the changes are reviewed and approved, they can be merged into the main branch to avoid conflicts and prevent losing each other's work.