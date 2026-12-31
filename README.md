# PadhAI – Your Textbook, Your Language
 
Turns an English, Marathi or Hindi textbook page (text or photo) into a study pack in Hindi, Marathi or English, with word meanings: simple explanation, summary, worked example, 3-question quiz, audio. Built for first-generation, regional-medium students (AnitaB.org India – Accessible Learning).
 
## Run
1. Host the folder (GitHub Pages: Settings > Pages > main branch) or open `index.html`.
2. Get a free Gemini key at aistudio.google.com, paste it in the app (stored only in your browser).
 
## Offline
A service worker caches the app; generated packs are saved in localStorage and audio uses the browser's text-to-speech. Generation needs internet.
 
## Stack
HTML/JS PWA, Gemini API (multimodal: OCR + translation + simplification + quiz in one call), Web Speech API.
 
## Responsible AI
Answers are grounded only in the uploaded page; the app itself stores no photos (they are sent to the Gemini API, whose free tier may use data to improve Google products); key stays on device; translations should be teacher-verified before classroom use.
 
