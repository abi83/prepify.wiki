# Requirements

## Auth
- Sign in / sign out with Google
- All data scoped to the authenticated user

## Upload & OCR
- Upload a photo or image of a textbook page
- Text is extracted in-browser using Tesseract.js — no image is sent to any server
- User can preview and edit the extracted text before generating questions

## API Key
- User supplies their own OpenAI API key (BYOK)
- Key and model selection are stored in `localStorage`
- Key is sent directly to OpenAI from the browser — never proxied through a server

## Study Material Generation
- App processes extracted text and produces questions of five types:
  - **Flashcards** — concept ↔ explanation
  - **Single-choice MCQ** — one correct answer from four options
  - **Multiple-choice MCQ** — one or more correct answers
  - **Fill-the-gap** — complete the sentence
  - **Sorting** — arrange items in the correct order
- User can configure question count (5–20) and which types to include
- Generated material is saved as a named prep (title assigned by LLM)

## Study Modes
- **Flashcards** — flip cards one by one
- **Quiz** — answer questions one at a time with immediate feedback
- **Test** — mixed questions, scored at the end with a summary

## Prep History
- User sees a list of all past preps
- Can open any prep to study or retake the test
- Scores are recorded per prep per attempt

## Generation Recovery
- If the pipeline is interrupted (network drop, browser close), the next generation attempt resumes from the last saved checkpoint
- No questions are regenerated if they were already saved
