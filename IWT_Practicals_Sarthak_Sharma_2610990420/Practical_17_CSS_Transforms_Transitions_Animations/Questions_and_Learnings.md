# Experiment 17: CSS Transforms, Transitions and Animations

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To bring a webpage interface to life using 2D CSS transforms (translateY, scale, rotate), smooth state transitions, multi-step @keyframes animations, and prefers-reduced-motion accessibility support.

---

## 2. Viva & Conceptual Questions

### Q1. How do CSS transitions differ from @keyframes animations?
**Answer:** CSS transitions smoothly interpolate property changes between two states triggered by user interaction (such as :hover), whereas @keyframes animations define multi-step sequences that can run automatically on load, loop infinitely, and operate without user triggers.

### Q2. Why are transform and opacity preferred for hardware-accelerated animations?
**Answer:** Modern browsers composite transform (translate, scale, rotate) and opacity changes directly on the GPU without triggering expensive layout recalculations (reflows) or repaints, resulting in smooth 60fps motion.

### Q3. What is the purpose of the @media (prefers-reduced-motion: reduce) query?
**Answer:** It respects the operating system's accessibility preference for users who experience motion sickness or vestibular disorders by disabling non-essential animations and transitions.

### Q4. How do multiple transform functions combine in transform: translateY(-10px) scale(1.05)?
**Answer:** Space-separated transform functions execute in sequence on the element's coordinate space—lifting the card upward by 10px while enlarging it by 5% on hover.

---

## 3. Key Learnings & Professional Takeaways

- Learned how to combine CSS transform functions with transition timing properties for responsive hover micro-interactions.
- Built custom @keyframes sequences (slideDown, fadeIn, bounce) to animate page entry and focal headings.
- Implemented @media (prefers-reduced-motion: reduce) as an accessibility safeguard for motion-sensitive users.
