# Experiment 18: Bootstrap Grid System and Utility Classes

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To rapidly prototype a responsive webpage layout using Bootstrap 5's 12-column responsive grid system (.container, .row, .col-*) and spacing, color, shadow, and typography utility classes.

---

## 2. Viva & Conceptual Questions

### Q1. How does Bootstrap's 12-column responsive grid work in col-12 col-md-6 col-lg-4?
**Answer:** Bootstrap divides every .row into 12 virtual columns. On extra-small mobile screens (<768px), col-12 spans all 12 columns (1 card per row); on medium tablets (>=768px), col-md-6 spans 6 columns (2 cards per row); and on large desktops (>=992px), col-lg-4 spans 4 columns (3 cards per row).

### Q2. What do Bootstrap spacing utility classes like my-5, p-4, mx-3, and g-4 stand for?
**Answer:** m stands for margin, p for padding, and g for grid gutter; y sets top and bottom, x sets left and right; and the scale 0–5 maps to multiples of the base spacer (e.g., my-5 sets top/bottom margin to 3rem).

### Q3. What is the purpose of the h-100 class on Bootstrap cards inside a grid row?
**Answer:** h-100 sets height: 100%, ensuring that all cards within the same grid row stretch to match the height of the tallest card.

### Q4. What are the advantages of loading Bootstrap via a CDN?
**Answer:** A Content Delivery Network (CDN) serves minified CSS/JS from geographically distributed edge servers with built-in browser caching and zero local setup overhead.

---

## 3. Key Learnings & Professional Takeaways

- Learned how to construct mobile-first responsive layouts rapidly using Bootstrap's container-row-column architecture.
- Applied utility-first styling classes for spacing, background themes, shadows, and alignment without writing custom CSS rules.
- Understood Bootstrap's responsive breakpoint prefixes (sm, md, lg, xl, xxl).
