# Experiment 20: HTML/CSS Debugging and Validation

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To inspect a broken webpage using Browser Developer Tools, identify layout alignment, broken anchor links, and syntax bugs (such as mismatched quotes in inline event handlers and unclosed CSS braces), and validate the corrected markup via W3C validators.

---

## 2. Viva & Conceptual Questions

### Q1. How do Browser Developer Tools (Elements, Styles, and Console tabs) help debug HTML/CSS issues?
**Answer:** The Elements and Styles panels let developers inspect the live DOM tree, visualize box-model spacing, and toggle CSS rules in real time to fix alignment issues, while the Console tab flags JavaScript syntax errors and broken resource paths.

### Q2. What syntax bug occurs when double quotes are nested inside a double-quoted HTML attribute (e.g., onclick="alert("Hello")")?
**Answer:** The inner double quote prematurely terminates the HTML attribute value, causing a syntax error in the JavaScript handler. Using single quotes inside double quotes (onclick="alert('...')") or attaching listeners via addEventListener resolves the conflict.

### Q3. Why is validating HTML and CSS with the W3C Markup and CSS Validation Services important?
**Answer:** W3C validators detect unclosed tags, duplicate IDs, obsolete attributes, and malformed CSS rules that might render inconsistently across different browsers or break assistive technologies.

### Q4. What causes internal navigation links (e.g., href="#courses") to fail?
**Answer:** Broken anchor links typically result from a missing id attribute on the target section, a typo or case mismatch between href and id, or duplicate id values on the same page.

---

## 3. Key Learnings & Professional Takeaways

- Developed a systematic debugging workflow using Browser Developer Tools (Elements, Computed Box Model, and Console) to isolate layout and scripting errors.
- Corrected quote-escaping issues in inline JavaScript handlers, mismatched media query braces, and broken internal fragment links.
- Learned how to verify standards compliance using W3C HTML and CSS validation checks.
