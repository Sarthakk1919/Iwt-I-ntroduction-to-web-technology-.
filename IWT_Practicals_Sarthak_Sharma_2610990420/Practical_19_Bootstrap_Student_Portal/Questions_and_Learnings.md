# Experiment 19: Student Portal using Bootstrap Components

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To build an interactive student portal interface integrating Bootstrap's collapsible Navbar, Alert banners, Cards, Grid-aligned Forms (.form-control, .form-select), and Buttons.

---

## 2. Viva & Conceptual Questions

### Q1. How does Bootstrap's responsive Navbar collapse on smaller viewports?
**Answer:** The navbar-expand-lg class displays links horizontally on large screens (>=992px) and collapses them into a toggleable hamburger menu on smaller screens using Bootstrap's JavaScript collapse plugin (data-bs-toggle="collapse" and data-bs-target="#menu").

### Q2. Why is bootstrap.bundle.min.js required in this practical?
**Answer:** Interactive Bootstrap components such as collapsible navbars, dropdowns, modals, and tooltips rely on Bootstrap's JavaScript bundle (which includes Popper.js) to handle toggle events and ARIA state updates.

### Q3. What styling do .form-label, .form-control, and .form-select provide?
**Answer:** They apply standardized block-level label spacing, full-width input styling, consistent padding, rounded borders, and smooth blue focus rings across all browsers.

### Q4. How does the ms-auto class align navigation items in Bootstrap 5?
**Answer:** ms-auto applies margin-inline-start: auto (left margin in LTR languages), pushing the navigation list to the right side of the navbar container.

---

## 3. Key Learnings & Professional Takeaways

- Integrated multiple pre-styled Bootstrap 5 UI components (Navbar, Alerts, Cards, Forms) into a cohesive web application.
- Configured responsive mobile navigation toggles using HTML data-bs-* attributes and Bootstrap's JS bundle.
- Built multi-column responsive forms by nesting Bootstrap grid columns inside a <form> card.
