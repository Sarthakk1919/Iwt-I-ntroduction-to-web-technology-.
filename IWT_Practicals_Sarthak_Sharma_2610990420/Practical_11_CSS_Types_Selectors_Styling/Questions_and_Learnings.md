# Experiment 11: CSS Types, Selectors and Text Styling

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To demonstrate the three methods of applying CSS (inline, internal, and external stylesheets) alongside element, class, and ID selectors, typography, and text formatting properties.

---

## 2. Viva & Conceptual Questions

### Q1. Compare Inline, Internal, and External CSS in terms of scope and maintainability.
**Answer:** Inline CSS applies directly to a single element via the style attribute (hardest to maintain); Internal CSS lives inside a <style> tag in <head> and styles a single HTML document; External CSS resides in a separate .css file linked via <link>, allowing consistent styling across an entire multi-page website.

### Q2. What is the priority order when Inline, Internal, and External CSS conflict on the same property?
**Answer:** Inline CSS has the highest cascade priority (unless overridden by !important), followed by Internal and External CSS based on selector specificity and source order (whichever rule appears later wins when specificity is equal).

### Q3. When should a class selector (.) be chosen over an ID selector (#)?
**Answer:** A class selector is reusable across multiple elements on a page, whereas an ID selector targets a single unique element and carries much higher specificity.

### Q4. Which CSS properties control typography and text decoration?
**Answer:** font-family, font-size, font-style, font-weight, line-height, text-align, color, and text-decoration control font appearance and text layout.

---

## 3. Key Learnings & Professional Takeaways

- Learned how to separate presentation from HTML structure using external stylesheets (style.css) while understanding when internal or inline styles are used.
- Practiced targeting elements via element, class, and ID selectors.
- Styled typography, alignment, colors, and text decorations across headings and body paragraphs.
