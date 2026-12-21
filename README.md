# Screen Brightness pages

Static pages for the Screen Brightness Chrome extension, served from GitHub Pages:

- `/welcome/` — opens once after installation: pin the extension and open it.
- `/uninstall/` — optional exit survey, opens when the extension is removed.
- `/feedback/` — optional free-text feedback from the 1–3 star rating prompt.
- `/privacy/` — the privacy policy.

Serve the repository root to preview the pages. Fonts and icons are served locally from `assets/`. The uninstall and feedback pages send to a Google Form; the form IDs and entry fields are set in the `FORM_ID`, `ENTRY_REASON` and `ENTRY_DETAILS` constants in their `index.html`.
