# Cheng Gong bilingual resume website

## Files
- `index.html`: standalone responsive bilingual portfolio homepage (no Bootstrap/jQuery dependency).
- `resume-en.pdf`: English CV download.
- `resume-zh.pdf`: Chinese CV download.

## Deploy
Upload these three files to the same directory on your web server, replacing the old `index.html` after backing it up.
The homepage links to the two PDF files using relative paths, so keep the filenames unchanged.

## Notes
- Language selection defaults to the browser language and is remembered in localStorage.
- The page is responsive and includes print styles.
- The existing `head.jpg` is not required; the new layout uses a text-based identity header.
- Contact details are intentionally limited to the email address already displayed in the previous public page. Add a phone number or WeChat only if you explicitly want them public.
- Review company names, dates, figures, and public contact information before publishing.
