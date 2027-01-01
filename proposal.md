# Dot Bookstore – Website Overhaul Proposal

## 1. Today's Site

The current Dot Bookstore website is a simple static website built with HTML and CSS. It provides a basic homepage, but the book catalogue needs updating and the website needs better mobile support. Customers also cannot search for books, place orders, or receive notifications when a book becomes available.

The main problems identified in the original client brief and Lighthouse baseline are:

- Slow loading performance, especially on mobile devices.
- Accessibility issues, including low-contrast text and missing image alt text.
- Missing features such as book search and a "Notify me" form.

## 2. Lighthouse Audit

The current GitHub Pages version was tested using Lighthouse on Mobile.

| Category       | Score | Finding / Observation                                                           | Proposed Action                                               |
| -------------- | ----: | ------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Performance    |    97 | Five long main-thread tasks were detected; the longest reported task was 355ms. | Investigate long tasks and keep JavaScript lightweight.       |
| Accessibility  |   100 | No failing accessibility audits were reported.                                  | Maintain semantic HTML, alt text, and keyboard accessibility. |
| Best Practices |   100 | No failing Best Practices audits were reported.                                 | Continue using secure HTTPS and current web standards.        |
| SEO            |   100 | No failing SEO audits were reported.                                            | Maintain page titles, descriptions, and meaningful content.   |

![Lighthouse scores](images/lighthouse-before.png)

Additional Lighthouse insights included a 494ms critical request path involving the HTML page and CSS file, and a 380ms element render delay for the main heading (h1). These are opportunities for further investigation, not confirmed failing audits.

## 3. Goals

The project aims to achieve the following measurable goals:

- Maintain a mobile Lighthouse Performance score of at least 95.
- Maintain Accessibility, Best Practices, and SEO scores of at least 95.
- Keep Largest Contentful Paint (LCP) below 2.5 seconds on mobile.
- Provide a searchable book catalogue and a working "Notify me" feature.

## 4. Proposed Pages & Features

- **Home page:** A responsive introduction to the bookstore, with navigation and featured books. This page can remain static.
- **About page:** Information about the bookstore. This page can remain static because its content does not change frequently.
- **Book catalogue:** A searchable and filterable list of books. It can initially use static JSON data and client-side JavaScript. An API and database can be added later if the catalogue needs frequent updates.
- **Notify me form:** Customers can submit their email address to request notifications when a book becomes available. The form will validate email addresses on both the client and server sides, provide clear feedback for invalid submissions, and prevent duplicate subscriptions using a unique email-and-book combination. A secure backend or trusted form service will store submissions and manage notifications.

A hybrid approach is recommended: keep the frontend lightweight and static where possible, and use a backend service only for features that require data storage and processing.

## 5. Tools & Technologies

- HTML5 and CSS3 for page structure and styling.
- JavaScript for search, filtering, and frontend interactions.
- Git and GitHub for version control and collaboration.
- GitHub Pages for hosting the static frontend.
- A backend API and database, or a trusted form service, for the Notify me feature.

## 6. Implementation Plan

**Phase 1 – Foundation and Design**

- Review the existing website and organize its pages.
- Improve the responsive layout for mobile devices.
- Fix accessibility issues such as contrast and missing alt text.

**Phase 2 – Catalogue and Features**

- Add an updated book catalogue.
- Implement search and filtering.
- Build the Notify me form and connect it to a suitable backend or form service.

**Phase 3 – Testing and Deployment**

- Test the website on mobile and desktop.
- Run Lighthouse audits and address important findings.
- Review functionality, accessibility, and performance before deployment.

## 7. Git Workflow

- Keep `main` as the stable branch.
- Create a separate branch for each feature or task, using clear names such as `feature/book-search` or `feature/notify-form`.
- Commit changes with clear and descriptive messages.
- Open a Pull Request (PR) for each completed task.
- Ask a teammate to review the changes, leave comments, and request improvements when needed.
- Address review feedback with additional commits.
- Merge the PR into `main` only after review and approval.

## 8. Risks & Mitigation

- **Risk: Performance may decrease as new features are added.**  
  **Mitigation:** Keep JavaScript lightweight, optimize images, and run Lighthouse tests after major changes.

- **Risk: Customer email submissions may be lost or exposed.**  
  **Mitigation:** Use a trusted form service or a secure backend, validate input, protect stored data, and test the notification workflow.

---

# Part A – Initial Planning Questions

## 1. Static Site or Full-Stack Web App?

I recommend a hybrid approach rather than making every part of the website full-stack. The About page can remain static because its content rarely changes. The book catalogue can initially use static data with JavaScript for searching and filtering, while an API and database can be introduced if the catalogue requires frequent updates. The Notify me form needs a backend or a trusted form service to store email submissions and manage notifications securely.

## 2. Three Most Important Problems in the Original Lighthouse Audit

The original website's Lighthouse scores were Performance 38, Accessibility 72, Best Practices 75, and SEO 80. The most important issues are the large 2.4 MB hero image and slow loading on mobile, which affect visitors with slower connections; low-contrast text, which makes reading difficult for users with visual impairments; and missing alt text on book covers, which affects screen-reader users. I would optimize and compress the hero image, improve text contrast, and add descriptive alt text to images. These improvements would make the website faster and more accessible.

## 3. Implementation Plan and Git Workflow

First, I would improve the website structure, mobile layout, and accessibility because these are essential for a good user experience. Second, I would build the searchable catalogue and Notify me feature to address the main customer requirements. Third, I would test the website, run Lighthouse audits, and fix any remaining issues before deployment. I would use separate Git branches for tasks, open Pull Requests for review, address feedback with additional commits, and merge changes into the main branch after approval.
