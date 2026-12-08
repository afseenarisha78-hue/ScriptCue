# ScriptCue

**A stage-aware, line-by-line script delivery and pacing assistant built for speakers, presenters, debaters, and storytellers.**

**Live App:** [afseenarisha78-hue.github.io/ScriptCue](https://afseenarisha78-hue.github.io/ScriptCue/)  
**Product Case Study:** [Read the Full Case Study](./CASE_STUDY.md)  
**Share Feedback:** [User Feedback Form](https://forms.gle/f31PjwmhH7b6x3FT6)

## Live Desktop Walkthrough

[![ScriptCue Desktop Walkthrough](https://img.youtube.com/vi/cvM1X8cGsrY/maxresdefault.jpg)](https://youtu.be/cvM1X8cGsrY)

> *Click the preview above to watch a full desktop walkthrough—covering stage & language selection, automatic pause/tone detection, part splitting & merging, word annotations, and live rehearsal modes.*


---

## Why ScriptCue?
Standard documents and teleprompters often create friction during live practice—awkward scrolling, lost lines, inconsistent pauses, and formatting issues when copying or annotating text. 

ScriptCue reduces cognitive load during rehearsal by breaking scripts into clean, line-by-line cues with customizable tone markers and pause indicators, letting speakers focus on delivery rather than wrestling with their screen.

---

## Key Features
* **Multi-Mode Rehearsal:** Tailored flows for **Presentations**, **Debates**, **Storytelling**, and informal speaking scenarios.
* **Line-by-Line Focus & Custom Annotations:** Highlight specific words, add pause cues, and mark tonal shifts directly inside your script without breaking layout formatting.
* **Banglish Support:** Built for real-world bilingual speaking contexts where scripts mix English and Romanized Bangla.
* **Tactile Theme Switching:** Clean, distraction-free visual themes with intuitive micro-interactions (including long-press / swipe-down theme switching) for comfortable reading in different environments.

---

## Product Decisions & Scope Trade-Offs
ScriptCue was designed around reliability, user control, and low friction rather than feature bloat:
* **Human-in-the-Loop Tone Control:** Instead of adding a heavy AI layer that frequently misreads nuance in Bangla/Banglish delivery, ScriptCue empowers speakers to customize their own tone and pause markers accurately.
* **Intentional Exclusions (No Built-in OCR or Auto-Translation):** Handwritten image scanning, PDF/DOC parsing, and automated translation were deliberately excluded to avoid inaccurate outputs and keep the interface fast. Users can leverage dedicated tools like Google Lens/Translate when needed and paste clean text straight into ScriptCue.

---

## Current Limitations & Roadmap
* **Input Format:** Currently supports direct text input/paste rather than direct `.pdf`, `.docx`, or handwritten image uploads.
* **Next Steps:** Iterating on pacing controls and annotation workflows based on user responses from the [feedback form](https://forms.gle/f31PjwmhH7b6x3FT6).

---

## Tech Stack
* HTML5, CSS3, Vanilla JavaScript
* Hosted via GitHub Pages
