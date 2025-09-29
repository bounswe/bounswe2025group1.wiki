# Community Garden Planner – Frontend Team Report on New Expectations

## 1. Accessibility and WCAG 2.1 AA Compliance

Improving accessibility is a key objective for the new development phase. Our goal is to ensure that the platform is usable and inclusive for users of all abilities. Below is our implementation plan aligned with WCAG 2.1 AA standards.

### 1.1 Text Alternatives
- Provide descriptive `alt` text for all non-text elements (images, icons, illustrations).
- Use ARIA labels (`aria-label`, `aria-describedby`, `aria-labelledby`) to describe interactive elements when standard HTML is insufficient.
- Ensure that icons and SVGs used as buttons or navigation elements are accessible through meaningful text alternatives.

### 1.2 Color and Contrast
- Apply a minimum color contrast ratio of **4.5:1** for text and **3:1** for large text and graphical objects. [[Source]](https://webaim.org/resources/contrastchecker/)
- Provide a **high-contrast mode toggle** to improve readability for visually impaired users.
- Avoid conveying information using color alone (e.g., combine color indicators with icons or text).

### 1.3 Keyboard Navigation
- Ensure that all pages, components, and interactive elements are fully navigable using only a keyboard (`Tab`, `Shift+Tab`, `Enter`, `Space`).
- Maintain a logical and predictable tab order across pages.
- Add visible focus indicators to interactive elements to enhance navigation for keyboard and assistive technology users.

### 1.4 Consistent and Predictable Navigation
- Use a consistent layout and navigation structure across all pages.
- Keep navigation menus, headers, and footers in the same positions and with the same labels.
- Implement breadcrumbs and skip-navigation links for easier movement through the platform.

### 1.5 Compatibility with Assistive Technologies
- Use semantic HTML (`<main>`, `<nav>`, `<header>`, `<section>`, `<button>`, etc.) to improve screen reader compatibility.
- Test with screen readers (NVDA, VoiceOver) to ensure proper content reading order and labeling.

### 1.6 Responsive and Scalable Interfaces
- Ensure all UI components are responsive and adapt to various screen sizes and orientations.
- Allow text scaling up to **200%** without loss of functionality or content overlap.
- Provide adjustable font sizes and spacing for better readability.

---

## 2. Internationalization (i18n) and Localization (l10n) [[Source]](https://en.wikipedia.org/wiki/Internationalization_and_localization)

To support a diverse user base, the platform will adopt best practices for internationalization, enabling future localization into multiple languages and regions.

### 2.1 Language and Translation
- Use a translation framework (e.g., `react-i18next`) to separate UI text from code and store it in language resource files.
- Avoid hardcoded text in components; instead, reference translation keys.
- Use **standard language tags (BCP 47)** (e.g., `en-US`, `tr-TR`) to identify content language and support automatic language detection.

### 2.2 Right-to-Left (RTL) Support
- Design layouts and components to support both **left-to-right (LTR)** and **right-to-left (RTL)** scripts.
- Test mirrored UI layouts for languages such as Arabic or Hebrew.
- Ensure bidirectional text support where user-generated content may include mixed scripts.

### 2.3 Locale-Aware Formatting
- Use `Intl` APIs (e.g., `Intl.DateTimeFormat`, `Intl.NumberFormat`) to display:
  - Dates and times according to user locale preferences.
  - Numbers, currencies, and measurement units with appropriate formatting.
- Allow users to set their preferred locale in their profile settings.

### 2.4 Multilingual Accessibility
- Add `lang` attributes to the root HTML element and dynamically update them based on the selected language.
- Ensure screen readers recognize language changes and read text with correct pronunciation.
- Provide translated text alternatives and ARIA labels when localization is applied.

---

## 3. Inclusive Design

### 3.1 Designing for Diversity
- Support **assistive technologies** (screen readers, voice control, keyboard-only navigation) to ensure that the widest range of users can participate without barriers.
- Support **Location Pickers** for address inputs (new) to improve UX and accessibility.

### 3.2 Accessibility Settings
- Provide **user preferences** for font size, color contrast, and language.
- Include **theme options** (e.g., light/dark modes, high-contrast mode).
- Offer **content format options** (e.g., text, audio summaries, simplified views) to suit diverse learning styles and needs.

### 3.3 Media Support
- Support images for gardens and forum posts for problem solving, discoverability & to overcome language barriers.
---

## 4. Valuing Contributions and Encouraging Participation

A key part of fostering community engagement is **recognizing user contributions** and providing feedback that encourages ongoing involvement.

### 4.1 Recognition and Feedback Loops
- Display **badges**, **achievements**, or **“Top Contributor” labels** for active users.
- Add **likes**, **reactions**, and/or **upvotes** to forum posts and comments.
- Add a **best answer** selection mechanism for forum questions.
- Provide **in-app notifications** when contributions receive engagement or when milestones are reached.

### 4.2 Visible Impact
- Highlight how a user’s activity contributed to garden progress (e.g., “Your task completion helped increase the harvest by 20%”).
- Include **“impact summaries”** on profile pages to motivate continuous participation.

---

## 5. Community Health and Safe Interaction

Fostering a respectful, diverse, and collaborative environment is critical. The frontend plays a central role in enabling positive social dynamics.

### 5.1 Encouraging Constructive Dialogue
- Implement **threaded discussions** and **comment sorting** to promote quality conversations.
- Design **discussion guidelines banners** or tooltips visible before posting.
- Add features that encourage diverse voices, such as **topic suggestion prompts** or **“unanswered questions” highlights**.

### 5.2 Moderation and Safety Tools
- Provide **“Report”** buttons next to posts and comments.
- Design clear and transparent **reporting workflows** (e.g., confirmation dialogs, follow-up messages).
- Implement **warning messages** for potentially harmful behavior and automated **flagging systems** for repeat violations.

### 5.3 Account Creation and Identity Handling

- Unique usernames and identity validation to prevent malicious use or spam for trust and credibility. Adding input restrictions or authentication gateway components, like sign-in with Gmail, can be done.
---

## 6. Visibility of Community Impact

Transparency and feedback loops make users feel their participation matters. Frontend components will visualize how the collective community shapes the platform.

### 6.1 Dashboards and Analytics
- Create **community progress dashboards** that show metrics like tasks completed, harvest totals, or participation levels.
- Use **interactive charts and infographics** to highlight milestones and growth over time.
- Provide **personalized analytics** to show how individual contributions fit into the broader community impact.

### 6.2 Storytelling and Highlighting Change
- Include a **“Community Highlights”** section showcasing success stories, impactful collaborations, or popular forum discussions.
- Enable users to **filter analytics** by garden, region, or project type to see the impact relevant to them.

---

## 7. Design Patterns to Support Smart Environments

### 7.1 Adaptive Interfaces
- Use **responsive layouts** that adjust to device type, screen size, and user preferences.
- Incorporate **context-aware UI elements** (e.g., show localized gardening tips or weather-based task suggestions).

### 7.2 Collaborative Intelligence
- Display **community-driven recommendations** (e.g., most popular tasks, trending forum topics).
- Use feedback and user behavior data to **adapt UI priorities** (e.g., highlight under-discussed topics or neglected tasks).

### 7.3 Inclusive Visualization
- Present important data in multiple formats — **visual charts, textual summaries, audio narrations, or haptic feedback** (where applicable).
- Ensure all visualizations are **accessible and screen-reader compatible** with alt text and descriptions.

### 7.4 Community Analytics
- Surface community strengths (e.g., most active gardens, most productive regions).
- Display **early warnings** about inactivity, underperformance, or potential conflicts.
- Use analytics to guide improvements and encourage collaborative problem-solving.

---