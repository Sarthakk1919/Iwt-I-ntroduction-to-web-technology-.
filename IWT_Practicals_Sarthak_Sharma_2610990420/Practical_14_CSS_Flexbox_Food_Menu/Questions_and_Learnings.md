# Experiment 14: Responsive Food Menu using CSS Flexbox

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To construct a responsive food menu catalogue using CSS Flexbox properties for flexible item sizing, wrapping, main-axis distribution, and cross-axis card alignment.

---

## 2. Viva & Conceptual Questions

### Q1. What is the difference between justify-content and align-items in CSS Flexbox?
**Answer:** justify-content aligns and distributes flex items along the main axis (horizontally when flex-direction is row), whereas align-items aligns items along the perpendicular cross axis (vertically in a row layout).

### Q2. What do the three values in flex: 1 1 220px represent?
**Answer:** They are shorthand for flex-grow: 1 (items expand equally to fill remaining space), flex-shrink: 1 (items shrink proportionally if needed), and flex-basis: 220px (each card's ideal starting width before wrapping).

### Q3. How does nested Flexbox inside .card keep the 'Order Now' buttons aligned at the bottom?
**Answer:** Setting display: flex, flex-direction: column, and justify-content: space-between on each .card distributes vertical space evenly so buttons align along the bottom edge regardless of description text length.

### Q4. Why is flex-wrap: wrap essential for responsive Flexbox galleries?
**Answer:** Without flex-wrap: wrap, Flexbox forces all items onto a single row, causing overflow or extreme squishing on smaller screens; wrapping allows cards to flow cleanly onto new rows.

---

## 3. Key Learnings & Professional Takeaways

- Mastered one-dimensional layout design with CSS Flexbox across both outer containers and inner card components.
- Learned how flex-grow, flex-shrink, flex-basis, and flex-wrap enable fluid card grids without rigid fixed-pixel math.
- Combined Flexbox with a mobile media query to transition smoothly from a multi-column row to a single-column stack.
