# Product Case Study: ScriptCue

**Role:** Product Owner & UX Architect (AI-Assisted Development)  
**Live Product:** [afseenarisha78-hue.github.io/ScriptCue](https://afseenarisha78-hue.github.io/ScriptCue/)  
**User Feedback Loop:** [Active Feedback Survey](https://forms.gle/f31PjwmhH7b6x3FT6)  
**Overview:** [Back to README](./README.md)

---

## 1. Executive Summary
**ScriptCue** is a stage-aware, line-by-line script rehearsal and delivery assistant built for speakers, presenters, debaters, and narrators. Instead of forcing speakers to read from static documents or rigid teleprompters, ScriptCue breaks scripts into manageable rehearsal chunks with customizable pause indicators, tonal markers, word-level reminders, and bilingual (Banglish) support—reducing cognitive load during practice and live delivery.

---

## 2. Problem Statement
When preparing for spoken delivery—whether a formal presentation, competitive debate, informal talk, or dramatic narration—speakers rely heavily on static text editors (Google Docs, Notes, PDFs) or raw AI outputs. These tools create four recurring points of friction:

1. **Disruptive Scrolling & Eye Tracking:** Continuous blocks of text force awkward manual scrolling, causing speakers to lose their place mid-sentence.
2. **Inconsistent Pacing & Emphasis:** Standard text does not visually encode *where* to pause, *how long* to hold a beat, or *which words* carry vocal weight.
3. **Formatting Breakdown During Edits:** Copying scripts between tools to add personal annotations breaks line spacing and readability.
4. **Bilingual Nuance Gaps:** In multilingual speaking environments (such as English mixed with Romanized Bangla/Banglish), generic AI tools frequently misinterpret tone, leading to unnatural phrasing or inaccurate translations.

---

## 3. Target User Personas
To ensure the product solved a broad, repeatable pain point rather than a single narrow habit, ScriptCue was designed around three primary user personas:

* **The Student Presenter / Debater:** Needs clear structural chunking, emphasis markers on key arguments, and reliable pacing under time constraints.
* **The Informal / Bilingual Speaker:** Delivers speeches or talks blending English and Banglish, needing natural cadence cues without robotic phrasing.
* **The Storyteller / Voice Performer:** Requires repeatable pause consistency, pronunciation/stumble reminders, and emotional tone shifts across multi-line scripts.

---

## 4. Product Strategy & Key Trade-Offs
Rather than maximizing feature count, every decision in ScriptCue prioritized **reliability, low cognitive load, and user trust**:

| Feature / Decision | Choice Made | Product Rationale (The "Why") |
| :--- | :--- | :--- |
| **Tone & Pause Annotation** | Human-in-the-loop customization over automated AI tone tagging | Automated AI models frequently misread subtle emotional intent in Bangla and Banglish. Giving speakers fast manual control—alongside adjustable tone granularity (`Full`, `Minimal`, `Clean`)—guarantees 100% intent accuracy without latency or hallucination. |
| **OCR / PDF / DOCX Upload** | Deliberately excluded from MVP | Parsing handwritten notes, PDFs, and mixed-script documents introduces high error rates and UI bloat. Dedicated tools (like Google Lens) already solve scanning well; users can copy-paste clean text immediately. |
| **Built-in Translation** | Deliberately excluded from MVP | Machine translation often flattens cultural nuance or distorts the writer's original voice. Keeping ScriptCue focused strictly on *delivery* preserves user trust. |
| **Multi-Stage & Language Architecture** | Dedicated stages (`Story`, `Presentation`, `Speech`, `Debate`) + rotary language selector (`English`, `Banglish`, `Bangla`) | Broadens product utility across distinct speaking contexts while adapting pacing cues to each language workflow. |

---

## 5. UX & Interaction Design Decisions
Every screen was structured to feel tactile, calm, and distraction-free during live rehearsal:

* **Custom Chunking (`Edit parts`):** Lets users split or merge long paragraphs into bite-sized rehearsal blocks so they can practice round-by-round without wall-of-text fatigue.
* **Word-Level Reminders:** Allows speakers to highlight specific words and attach personal cues (e.g., *emphasize*, *slow down*, or *watch for stumbles*) directly inline.
* **Tactile Theme & Setting Controls:** Placed primary actions within easy thumb/cursor reach and added subtle micro-interactions—such as long-press / swipe-down theme switching and a rotary language dial—so users can adapt screen aesthetics without digging through cluttered menus.

---

## 6. Execution & Iteration Approach
* **AI-Accelerated Execution:** Leveraged AI coding tools to accelerate frontend implementation while owning product architecture, user flows, edge-case constraints, and visual polish.
* **Portfolio Progression:** Built upon UX lessons from an earlier shipped utility web app (*Break Control Babes*, a theme-driven focus and hydration timer), advancing from simple state timers to multi-stage text parsing and interactive annotations.
* **Built-In Feedback Loop:** Embedded a structured Google Form directly into the product experience to capture real user pain points, stage preferences, and feature requests before committing to V2 scope.

---

## 7. Current Limitations & V2 Roadmap
* **Known Constraint:** Input is currently limited to pasted plain text rather than direct document or image uploads.
* **Planned V2 Focus (Driven by User Feedback):**
  1. Analyze survey responses to see which speaking stage (`Presentation`, `Debate`, `Speech`, or `Story`) drives the highest repeat usage.
  2. Refine custom pause presets and quick-tag shortcuts based on where users spend the most setup time.
  3. Add lightweight local-storage script saving so speakers can revisit annotated scripts across sessions without needing an account.
