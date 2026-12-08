# Experiment 21: Browser Compatibility and Performance Optimization

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To optimize a media-rich responsive webpage for faster initial load times and cross-browser visual consistency using image lazy loading, right-sized image parameters, object-fit cropping, and deferred media preloading.

---

## 2. Viva & Conceptual Questions

### Q1. How does loading="lazy" on <img> elements improve initial page load performance?
**Answer:** loading="lazy" defers downloading off-screen images until the user scrolls near them, reducing initial bandwidth consumption, lowering time-to-interactive, and speeding up first paint.

### Q2. What does preload="none" accomplish on <video> and <audio> elements?
**Answer:** preload="none" prevents the browser from downloading large audio or video files until the user explicitly clicks Play, saving megabytes of unnecessary data transfer on page load.

### Q3. How does object-fit: cover prevent image distortion in fixed-height gallery grids?
**Answer:** object-fit: cover scales the image to fill its 100% x 200px container while preserving its original aspect ratio, cropping excess edges cleanly instead of stretching or squashing the photo.

### Q4. What techniques ensure consistent rendering across Chrome, Firefox, Safari, and Edge?
**Answer:** Including a CSS reset (* { margin: 0; padding: 0; box-sizing: border-box; }), using standard HTML5/CSS3 features, supplying standard media codecs (MP4/MP3), and testing across multiple viewport widths.

---

## 3. Key Learnings & Professional Takeaways

- Learned practical frontend performance optimizations including native image lazy loading (loading="lazy"), appropriately sized image URLs (?w=600), and preload="none" on multimedia tags.
- Applied object-fit: cover to maintain uniform gallery thumbnail proportions across varying image aspect ratios.
- Verified cross-browser compatibility and responsive grid behavior across desktop, tablet (768px), and mobile (480px) breakpoints.
