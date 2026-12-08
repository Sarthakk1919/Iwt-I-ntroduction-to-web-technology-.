# Experiment 09: College Student Portal and Feedback Forms (UI/UX Principles)

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To design an intuitive, visually consistent college student portal incorporating structured navigation, card-based content sections, interactive forms, and dynamic user feedback messages.

---

## 2. Viva & Conceptual Questions

### Q1. Which core UI/UX design principles were applied in this student portal?
**Answer:** Visual hierarchy, color consistency (#253f68 primary palette against a neutral #f4f6f9 canvas), whitespace grouping via padded white section cards, clear affordances on hoverable buttons, and immediate system status feedback upon form submission.

### Q2. Why is event.preventDefault() called inside the JavaScript form submit handlers?
**Answer:** Calling event.preventDefault() stops the browser's default full-page reload on form submission so that JavaScript can process the input and update the on-page status message dynamically.

### Q3. How does box-sizing: border-box simplify styling full-width form inputs?
**Answer:** With width: 100% and box-sizing: border-box, padding and border thickness are included inside the 100% width calculation rather than causing inputs to overflow their parent card container.

### Q4. What is the purpose of role="status" on the confirmation paragraphs?
**Answer:** role="status" creates an implicit ARIA live region that politely notifies screen-reader users when dynamic confirmation text appears without interrupting their current workflow.

---

## 3. Key Learnings & Professional Takeaways

- Applied foundational UI/UX principles such as consistent color palettes, card-based content chunking, and clear visual feedback states.
- Learned how to intercept form submission events in JavaScript using addEventListener and update DOM status messages dynamically.
- Used centered max-width containers to maintain comfortable reading line lengths on wide desktop screens.
