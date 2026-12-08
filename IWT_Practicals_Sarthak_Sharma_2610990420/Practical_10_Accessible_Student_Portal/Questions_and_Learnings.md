# Experiment 10: Accessible Student Portal (WCAG & Keyboard Navigation)

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To enhance a student portal for web accessibility by implementing a skip-navigation link, high-contrast :focus-visible indicators, ARIA attributes, explicit form labels, and descriptive alt text.

---

## 2. Viva & Conceptual Questions

### Q1. What is the purpose of a 'Skip to Main Content' link, and how does it work?
**Answer:** A skip link allows keyboard-only and screen-reader users to bypass repetitive top navigation links with a single Tab press, jumping directly to <main id="main">. It stays off-screen until focused via :focus.

### Q2. Why is :focus-visible preferred over removing outlines (outline: none)?
**Answer:** Removing focus outlines makes keyboard navigation impossible because users cannot see which element is active. :focus-visible applies a clear high-contrast outline (#e5a000) specifically during keyboard navigation without cluttering mouse clicks.

### Q3. How do aria-label and aria-live="polite" improve assistive technology support?
**Answer:** aria-label provides a descriptive landmark name for navigation regions, while aria-live="polite" ensures screen readers announce dynamically updated confirmation messages as soon as the user finishes their current action.

### Q4. How does the autocomplete attribute on form inputs support accessibility?
**Answer:** Attributes like autocomplete="name" and autocomplete="email" help browsers autofill user information accurately, reducing cognitive and motor effort for users with disabilities.

---

## 3. Key Learnings & Professional Takeaways

- Learned practical WCAG accessibility techniques including keyboard focus management, skip links, and high-contrast color choices.
- Implemented ARIA attributes (aria-label, aria-live, role="status") to make dynamic feedback accessible to screen readers.
- Verified that every interactive control has a programmatically linked <label> and visible focus ring.
