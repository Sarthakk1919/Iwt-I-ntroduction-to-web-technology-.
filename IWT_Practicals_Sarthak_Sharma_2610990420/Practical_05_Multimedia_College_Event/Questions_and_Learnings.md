# Experiment 05: College Event Webpage — Image, Audio and Video

**Course:** Introduction to Web Technologies (`26CSE0106`)  
**Student:** Sarthak Sharma (`2610990420`) | **Batch / Group:** G9 | **Semester:** 1st Semester  
**Institution:** Chitkara University, Punjab

---

## 1. Objective / Aim
To build a rich multimedia college event webpage incorporating native HTML5 <img>, <audio>, and <video> elements with appropriate playback and accessibility attributes.

---

## 2. Viva & Conceptual Questions

### Q1. Why is the alt attribute mandatory on <img> tags?
**Answer:** The alt attribute provides descriptive fallback text when an image fails to load and is read aloud by screen readers for visually impaired users, while also aiding search engine image indexing.

### Q2. What is the purpose of placing multiple <source> tags inside <audio> or <video> elements?
**Answer:** Different browsers support different media codecs (such as MP4, WebM, or Ogg); providing multiple <source> elements allows the browser to select and play the first format it supports.

### Q3. What do the controls and poster attributes do on the <video> tag?
**Answer:** The controls attribute renders built-in play, pause, volume, and fullscreen UI controls, while the poster attribute specifies a preview thumbnail image displayed before video playback begins.

### Q4. Why should explicit width and height attributes be specified on images and videos?
**Answer:** Specifying intrinsic dimensions reserves the exact layout space before the media finishes downloading, preventing Cumulative Layout Shift (CLS) during page load.

---

## 3. Key Learnings & Professional Takeaways

- Learned how to embed native audio and video players directly in HTML5 without relying on third-party browser plugins.
- Understood media fallback mechanisms, MIME types (audio/mpeg, video/mp4), and preview poster frames.
- Applied accessibility and layout-stability best practices using descriptive alt text and explicit media dimensions.
