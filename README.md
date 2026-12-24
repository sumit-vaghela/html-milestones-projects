# HTML5 Milestones

Small business web pages built from scratch with modern HTML5, focused on semantic markup and keyboard accessibility. No frameworks, no page builders, and no copy-pasted templates.

## Projects

| File                          | Project                            | Focus                                                                                  | Status                  |
| :---------------------------- | :--------------------------------- | :------------------------------------------------------------------------------------- | :---------------------- |
| `01-freelancer-bio.html`      | Freelancer Personal Bio & Services | Document head, landmarks, headings, links, hero image, inline SVG                      | Completed               |
| `02-wp-blog-article.html`     | WordPress-Style Blog Article       | Breadcrumbs, editorial tags, figures, captions, embeds, SEO links                      | Completed               |
| `03-agency-pricing.html`      | Agency Pricing & Technical Specs   | Accessible tables, nested lists, description lists, `<details>`, `popover`, `<dialog>` | Completed (demo markup) |
| `04-client-booking-form.html` | Accessible Client Booking Form     | Forms, native validation, `enctype`/`accept`, ARIA states, focus                       | Completed               |

## Core Focus

- **Semantic HTML5:** Proper landmarks (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`) and strict heading hierarchy.
- **Keyboard Accessibility:** Working skip links, logical focus order, visible states, and native interactive elements before ARIA.
- **Media & Speed Basics:** Explicit image dimensions (`width` and `height`), `fetchpriority="high"` for hero images, and lazy loading below the fold.
- **Clean Markup:** Valid HTML aligned with the WHATWG HTML Living Standard.

## Learning Summary & Next Step

- **HTML5 Theory Check:** Scored **9/10** (revision area: `tabindex="-1"` programmatic focus vs tab order).
- **Next Repository:** Applying modern CSS3 styling and responsive layouts in `css3-practice-lab`.

## Quality Checks

Target checks for each project file before final sign-off:

- W3C Markup Validator (`0 errors / 0 warnings` target)
- Mouse-free keyboard test (`Tab`, `Shift+Tab`, `Enter`, `Space`, `Escape`)
- Chrome DevTools Accessibility Tree inspection
- VS Code formatting and lint checks (Prettier, HTMLHint, Code Spell Checker)

## How to Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/sumit-vaghela/html5-milestones.git
   ```
2. Open the folder in VS Code:
   ```bash
   cd html5-milestones
   ```
3. Open any `.html` file in a browser or launch it with the **Live Server** extension in VS Code.

## Author

**Sumit Vaghela (WP Sumit)**
WordPress web development student focused on clean code, performance, and accessibility.
GitHub: [github.com/sumit-vaghela](https://github.com/sumit-vaghela)
