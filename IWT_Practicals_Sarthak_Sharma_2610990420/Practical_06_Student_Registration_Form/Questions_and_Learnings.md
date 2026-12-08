# Experiment 06: Student Registration Form using HTML5 Controls

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To design an interactive student registration portal form incorporating text inputs, email and password fields, radio buttons, checkboxes, dropdown menus, textareas, and action buttons.

---

## 2. Viva & Conceptual Questions

### Q1. What is the difference between HTTP GET and POST methods in a <form>?
**Answer:** GET appends form data to the URL as query parameters (suitable for non-sensitive searches or bookmarks), whereas POST sends data inside the HTTP request body, which is required for passwords, large payloads, and state-changing submissions.

### Q2. How do radio buttons enforce single-choice selection while checkboxes allow multiple selections?
**Answer:** When multiple <input type="radio"> elements share the exact same name attribute, the browser groups them so only one option can be selected at a time; <input type="checkbox"> elements allow independent multi-selection.

### Q3. Why is the name attribute essential on every form input control?
**Answer:** The browser uses each control's name attribute as the key in the key-value pair submitted to the server; inputs without a name attribute are omitted from form submission.

### Q4. What is the difference between <input type="submit"> and <input type="reset">?
**Answer:** A submit button validates and transmits the form data to the URL specified in the form's action attribute, whereas a reset button restores all form fields to their initial default values.

---

## 3. Key Learnings & Professional Takeaways

- Gained hands-on experience selecting appropriate HTML5 input widgets for different data types (single-line text, masked passwords, single-choice radio groups, multi-choice checkboxes, and multi-line textareas).
- Understood how form attributes (action, method, name, value, placeholder) govern client-side data collection and submission.
- Learned how to associate <label> elements with input controls to improve form usability.
