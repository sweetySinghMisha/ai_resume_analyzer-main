# AI Resume Analyzer

A single-page web application that extracts text from résumés (PDF, DOCX, or TXT), accepts a target job description, and returns structured hiring-style feedback using the **Google Gemini** API. The UI is static HTML with embedded JavaScript and a separate stylesheet—no build step or server is required for the front end.

## Features

- Drag-and-drop or click-to-upload résumé files
- Client-side text extraction via **PDF.js** (PDF) and **Mammoth** (DOCX)
- Optional persistence of the Gemini API key in **localStorage** (browser only)
- Markdown-formatted analysis rendered with **Marked**
- Dark, responsive layout (see `styles.css`)

## Prerequisites

- A modern web browser (Chrome, Firefox, Edge, or Safari)
- A [Google AI Studio](https://aistudio.google.com/app/apikey) API key for Gemini

## How to Run

1. Clone or download this folder.
2. Open `index.html` in your browser (double-click, or use a simple static server if you prefer).
3. Paste your Gemini API key, upload a résumé, paste the job description, and click **Analyze Resume against Job Description**.

> **Privacy:** The API key and extracted résumé text stay in the browser except for the HTTPS request to Google’s API. Do not share your key or commit it to public repositories.

## Project Files

| File          | Role                                                |
|---------------|-----------------------------------------------------|
| `index.html`  | Structure, behaviour, Gemini integration, libraries |
| `styles.css`  | Layout, theme, typography, responsive rules        |
| `project_report.md` | BCA-style project documentation (print/export; regenerate with `python3 _build_report.py` after editing sources) |
| `_build_report.py` | Builds `project_report.md` from this README’s companion sources |

## Model

The app calls `gemini-2.5-flash` on the Generative Language API (`generateContent`). You may change the model name in `index.html` if your account supports a different endpoint.

## Academic Use

For hard-copy submission, follow your department’s formatting (font, margins, page numbers) and merge this `README` material with the formal **Certificate**, **Declaration**, and **Acknowledgement** pages supplied by your college. The detailed report is in `project_report.md`.
