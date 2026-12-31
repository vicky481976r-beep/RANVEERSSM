# ExaminerDesk — First working prototype

## Run it
1. Extract the ZIP file.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari).
3. Add examiner profiles, create an examination, add questions and maximum marks.
4. Upload a student's scanned answer sheet as a PDF.
5. Select **Check copy**, enter marks question-wise and save.
6. Open Results to review marks or export a CSV.

## Current prototype scope
- Responsive browser-based interface.
- Multiple examiner profiles (profile selection is local to the browser).
- Examination and question setup.
- PDF upload and in-app viewing.
- Manual question-wise marking, partial marks and remarks.
- Automatic totals, status and CSV export.
- Data is saved in browser localStorage.

## Important limitations
This is a working front-end MVP, not yet a production multi-user service. Data and examiner profiles are stored only in the current browser; they are not shared between devices or users and there is no secure login, server backup, role permissions or audit trail. The uploaded PDFs are stored in browser storage and this prototype limits each PDF to 12 MB. Do not use real confidential student records until authentication, secure file storage, database access controls and backups are implemented.

## Next production milestone
Connect Supabase (or another backend) for secure examiner accounts, shared examinations, PDF storage, role-based access, and a history of who awarded or changed each mark.
