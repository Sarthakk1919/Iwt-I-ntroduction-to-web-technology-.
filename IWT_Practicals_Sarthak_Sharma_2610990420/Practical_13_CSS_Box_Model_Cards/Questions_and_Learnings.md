# Experiment 13: Product/Service Cards using the CSS Box Model

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To design a multi-card product/service showcase demonstrating the CSS Box Model—content dimensions, padding, borders, margins, backgrounds, and box-sizing: border-box.

---

## 2. Viva & Conceptual Questions

### Q1. What are the four concentric layers of the CSS Box Model from innermost to outermost?
**Answer:** From inside out: Content (text/images sized by width/height), Padding (inner spacing around content), Border (perimeter line around padding), and Margin (outer transparent spacing separating adjacent elements).

### Q2. How does box-sizing: border-box differ from the default box-sizing: content-box?
**Answer:** Under content-box, padding and border are added on top of the declared width/height, making the rendered box larger than 250px. Under border-box, width and height encompass content, padding, and border together, ensuring predictable card sizing.

### Q3. Why is the universal selector rule * { box-sizing: border-box; } widely used in modern CSS?
**Answer:** Applying border-box globally prevents unexpected layout shifts and horizontal overflow when adding borders or padding to grid/flex items.

### Q4. How do padding and margin differ in terms of background rendering?
**Answer:** An element's background-color extends underneath both the content and padding areas up to the border, whereas margins are always transparent.

---

## 3. Key Learnings & Professional Takeaways

- Gained complete control over element spacing and sizing using the CSS Box Model.
- Understood why box-sizing: border-box is essential for consistent, predictable card dimensions.
- Combined borders, border-radius, internal padding, and external gaps to build clean product cards.
