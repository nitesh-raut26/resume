# Nitesh Raut — Resume Package

ATS-optimized **one-page** resume — Full Stack AI Engineer. Single-column, standard fonts, selectable text (parses 90%+ on Workday, Greenhouse, Lever, Taleo, iCIMS).

## Files
| File | Use |
|------|-----|
| **Nitesh_Raut_Resume.pdf** | Primary — one page. Submit this for online applications & email |
| **Nitesh_Raut_Resume.docx** | Word version — use only when a portal requires `.docx` |
| **Nitesh_Raut_Resume.html** | Editable source for the PDF |
| **Resume_Extras.md** | LinkedIn headline + About, ATS keyword bank, US/UK/Germany/India summaries |

## Editing & regenerating the PDF
1. Edit `Nitesh_Raut_Resume.html`.
2. Regenerate (keeps it one page — watch the page count if you add lines):
   ```bash
   cd ~/Documents/Nitesh_Raut_Resume
   "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
     --headless=new --disable-gpu --no-pdf-header-footer \
     --print-to-pdf="Nitesh_Raut_Resume.pdf" \
     "file://$PWD/Nitesh_Raut_Resume.html"
   ```

## Before you apply — checklist
- [ ] Add **certifications** (e.g., Azure/AWS) if any — there's room for a one-line section.
- [ ] Tailor keywords per job description (see `Resume_Extras.md`).
- [ ] Update LinkedIn headline + About from `Resume_Extras.md`.
- [ ] Confirm phone/email are current.
