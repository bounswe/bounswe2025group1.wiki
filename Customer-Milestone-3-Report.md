#### Deep Dive (New Implementations)

- **Standard:** WCAG 2.1 AA – Text Resizing and Accessibility  
- **Evidence:** Font resizing functionality implemented in PR [#476](https://github.com/bounswe/bounswe2025group1/pull/476), including a global font size selector, persistent user preferences, and ARIA-compliant controls. Manual accessibility testing and keyboard navigation verification were performed, and translations were added for all supported languages.  
- **Reasoning:** WCAG 2.1 AA requires that text can be resized without loss of content or functionality. The implemented font resizing feature allows users to adjust text size across the entire application while preserving layout integrity and usability, directly addressing accessibility needs for users with low vision or reading difficulties.

---

- **Standard:** Activity Streams 2.0  
- **Evidence:** Best answer selection feature implemented in PR [#483](https://github.com/bounswe/bounswe2025group1/pull/483), including backend support, frontend visualization, permission checks, and unit tests validating the selection logic.  
- **Reasoning:** Selecting or unselecting a best answer represents a clear and meaningful user activity related to content endorsement and discussion resolution. This interaction aligns with Activity Streams 2.0 principles by modeling user actions in a structured way and supporting social engagement and future activity feed extensions.
