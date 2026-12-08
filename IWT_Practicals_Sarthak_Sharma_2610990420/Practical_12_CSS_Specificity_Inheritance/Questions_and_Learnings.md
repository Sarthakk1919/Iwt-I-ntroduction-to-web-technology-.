# Experiment 12: CSS Selectors, Specificity and Inheritance

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To demonstrate element, class, ID, attribute, and descendant selectors while illustrating how CSS specificity weights and property inheritance determine final computed styles.

---

## 2. Viva & Conceptual Questions

### Q1. How is CSS specificity calculated when multiple rules target the same element?
**Answer:** Specificity is ranked in four tiers (from highest to lowest): Inline styles (1,0,0,0), ID selectors (0,1,0,0), Class/Attribute/Pseudo-class selectors (0,0,1,0), and Element/Pseudo-element selectors (0,0,0,1). In this experiment, #special (purple) overrides .details (green), which overrides p (black).

### Q2. What is CSS inheritance, and which properties are inherited by default?
**Answer:** Inheritance passes computed property values from a parent element down to its descendants. Text-related properties like color, font-family, font-size, and line-height inherit automatically (as seen in .info), whereas box-model properties like margin, padding, and border do not.

### Q3. How do attribute selectors work in CSS?
**Answer:** Attribute selectors such as input[type="text"] match elements based on the presence or exact/partial value of an HTML attribute without needing extra classes.

### Q4. What does the descendant combinator (.profile p) select?
**Answer:** A space between two selectors selects all <p> elements nested at any depth inside an element with the class .profile.

---

## 3. Key Learnings & Professional Takeaways

- Mastered CSS specificity rules to predict and resolve conflicting style declarations cleanly without overusing !important.
- Observed how inherited typography and color properties cascade from container sections to nested child elements.
- Used attribute and descendant combinator selectors to write cleaner, more targeted stylesheets.
