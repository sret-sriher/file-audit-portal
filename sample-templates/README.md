# Sample item templates (how placeholders work)

Three files to try in the portal. They hold no student data; they are made by
`python tools/make-sample-templates.py` into `web/public/sample-templates/`; the portal offers them
for download in the template editor (Template file → Sample templates) and on Admin → Placeholders.

| File | What it shows |
|---|---|
| `sample-slow-learners-atr.docx` | A real course file item, laid out like the COA slow learners ATR. The header lines (year / semester, programme, course, faculty, coordinator), the page header and footer and the signature block are placeholders; the tables are left empty for the faculty member. |
| `sample-ca-mark-statement.xlsx` | The same idea in Excel, with `{{…}}` placeholders and a Total IA formula. |
| `sample-placeholder-check.docx` | Every standard placeholder in a table beside its meaning. Upload it to any item, then download it from a course file to see what each one becomes there. |

## Trying it

1. Admin → Templates → open the Theory template (a draft or the published one) → the item
   (e.g. "Slow learners ATR") → **Template file** → upload `sample-slow-learners-atr.docx`.
   The editor lists the placeholders it found and warns about any it does not know.
2. Log in as a faculty member, open a course file, click the item → **Download the template**.
   The file comes back with that course file's course, class, batch, faculty and so on filled in.
3. The faculty member fills in the tables, saves, and uploads the file on the same item. The
   portal turns it into the stamped PDF.

## Writing your own

Type a placeholder anywhere in a Word, Excel or PowerPoint file: body text, tables, Word's page
header and footer, Excel cells.

- `<<course_code>>`, `{{course_code}}` and Word's mail-merge `«course_code»` all work.
- Not case-sensitive, and a space may stand for the underscore: `<<Course Code>>` works.
- Word splitting the text into pieces (spell check, a change of font halfway) does not matter.
- A placeholder the portal does not know is left as typed, so a spelling mistake shows up in the
  downloaded file. The template editor warns about it at upload.
- Need a name of your own (e.g. `<<subject_code>>`, a fixed text, or a value per course or class)?
  Add it in Admin → Placeholders. That page also lists every placeholder with its value for a
  course file you pick.

The full list: `institution, file, item, item_no, period, semester, course_code, course_name,
course_type, regulation, credits, faculty, designation, staff_id, faculty_email, coordinator,
department, department_code, hod, class, programme, programme_name, year_of_study, year_roman,
section, batch, semester_no, academic_year, class_department, class_department_code, file_name, date`.

Turning one of your own filled documents into a template: replace the values that change from
class to class (class, batch, year / semester, faculty, dates of download) with placeholders,
empty the tables of student rows, and upload it.
