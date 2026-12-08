# Experiment 07: HTML5 Form Validation Attributes

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To enforce client-side data integrity on a student registration form using native HTML5 constraint validation attributes including required, pattern, min, max, minlength, maxlength, and typed inputs.

---

## 2. Viva & Conceptual Questions

### Q1. How does the HTML5 pattern attribute validate user input?
**Answer:** The pattern attribute accepts a JavaScript regular expression (such as [0-9]{10} for a 10-digit phone number) and blocks form submission unless the input value matches the entire expression.

### Q2. What role does the title attribute play when paired with pattern validation?
**Answer:** When a pattern validation error occurs, browsers display the text inside the input's title attribute as part of the validation tooltip to guide the user on the expected format.

### Q3. How do minlength/maxlength differ from min/max?
**Answer:** minlength and maxlength restrict the character count of text-based inputs (<input type="text">, <textarea>), whereas min and max restrict the numeric or chronological range of <input type="number">, <input type="date">, or <input type="range">.

### Q4. Why is server-side validation still necessary even when HTML5 client-side validation is implemented?
**Answer:** Client-side validation improves user experience with instant feedback, but it can be bypassed via browser developer tools or direct HTTP requests; server-side validation is mandatory for security and database integrity.

---

## 3. Key Learnings & Professional Takeaways

- Learned how to implement zero-JavaScript client-side validation using built-in HTML5 constraint attributes.
- Practiced writing regular expression patterns for structured fields like names and 10-digit telephone numbers.
- Understood how typed inputs (email, tel, number) trigger appropriate virtual keyboards on mobile devices and enforce format checks.
