# Experiment 15: Responsive News Portal using Media Queries

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To build an adaptive multi-column news portal using CSS Grid, relative units (rem, %), viewport units (vw, vh), and responsive media query breakpoints for desktop, tablet, and mobile viewports.

---

## 2. Viva & Conceptual Questions

### Q1. How do relative units (rem, %) and viewport units (vw, vh) differ from fixed pixels (px)?
**Answer:** rem scales relative to the root <html> font size (respecting user browser zoom/font preferences), % scales relative to the parent container, and vw/vh scale directly as percentages of the browser viewport's width and height.

### Q2. How do CSS media query breakpoints adapt the news grid across device classes?
**Answer:** By default (desktop > 900px), the grid renders 3 equal columns (repeat(3, 1fr)). Below 900px (tablets), @media (max-width: 900px) switches to 2 columns, and below 600px (smartphones), @media (max-width: 600px) collapses to 1 column and stacks the navigation links vertically.

### Q3. What does the fr unit in grid-template-columns: repeat(3, 1fr) represent?
**Answer:** 1fr stands for one fractional unit of the available space in the grid container, dividing the row into three equal-width columns automatically after accounting for grid gaps.

### Q4. Why is the viewport meta tag necessary for media queries to work on mobile phones?
**Answer:** Without <meta name="viewport" content="width=device-width, initial-scale=1.0">, mobile browsers simulate a virtual desktop screen (~980px wide) and shrink the page instead of triggering mobile media queries.

---

## 3. Key Learnings & Professional Takeaways

- Learned how to combine CSS Grid with media query breakpoints to build seamless multi-device layouts (3-column desktop, 2-column tablet, 1-column mobile).
- Adopted scalable typographic and spacing units (rem, vw, vh) rather than rigid pixel measurements.
- Practiced testing responsive breakpoints using Browser Developer Tools' Device Toolbar.
