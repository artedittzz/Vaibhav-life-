# Vaibhav's Life — updated GSEB Class 12 Commerce PWA

## What's included
- Renamed app: Vaibhav's Life
- Seven separate subject sections: Accounts, Statistics, Economics, BA, English, Hindi, SPCC
- Advanced subject pages for the four main subjects; simpler sections for English, Hindi and SPCC
- Per-subject chapter checklist and question-count tracker
- Separate progress reports on dashboard and Progress page
- Local PDF import and viewing (PDFs are stored in this browser/device using IndexedDB)
- Hinglish + detailed step-by-step AI-teacher preferences displayed in the app
- Backup/export and restore for study progress
- PWA install and basic offline shell

## Important limitations
1. This package does not contain the textbook PDFs. Upload each PDF from your phone into its matching subject section. The PDFs are large; putting them in GitHub can exceed GitHub's per-file limit. They are stored locally in the browser on this device.
2. The AI Teacher interface is prepared but live AI answers are disabled until a secure backend endpoint is connected. Never put an AI provider secret/API key in `app.js` or any public GitHub file. The backend should accept a subject, user question, language=`Hinglish`, style=`Detailed step-by-step`, and relevant textbook context, then return the answer.
3. Chapter titles are not pre-filled because the uploaded PDFs are scanned/large and chapter structure should be verified from the actual book. Add exact chapter names from your textbook in each section.
4. Progress and imported PDFs are local to this browser. Export progress backup regularly. The JSON backup does not include the PDFs.

## Deploy update to the existing GitHub Pages site
1. Extract this ZIP on your phone.
2. Open the existing GitHub repository `board-mission-2027`.
3. Upload and replace `index.html`, `app.js`, `manifest.webmanifest`, `sw.js`, and `icon.svg` at the repository root.
4. Commit the changes.
5. Open repository Settings → Pages and confirm branch `main` and folder `/ (root)`.
6. Open `https://artedittzz.github.io/board-mission-2027/` in Chrome. If the old version remains, refresh after a minute or clear only the site's cached files.
7. If already installed, open the site again; Chrome may offer an app update. If not, use Chrome menu → Install app.

## Add your PDFs
Inside each subject choose Textbook PDF → choose PDF file(s) → Save selected PDF(s). For Accounts and Statistics add Part 1 and Part 2 in the same subject section. Add Economics and BA in their respective sections.
