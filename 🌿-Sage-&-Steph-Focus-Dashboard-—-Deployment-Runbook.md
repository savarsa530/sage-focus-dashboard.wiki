
## 1. Pull the Latest Changes
Code
git pull origin main
Ensure there are no merge conflicts before proceeding.

## 2. Start Local Development Server
Install dependencies and run the dev server:

Code
npm install
npm run dev
Open the local URL (usually http://localhost:5173) and perform a full UI review.

Use the Post‑Update QA Checklist after each batch of changes.

## 3. Build the Production Bundle
This simulates the exact build GitHub Pages will serve.

Code
npm run build
This generates a /dist or /build folder depending on your setup.

## 4. Preview the Static Build Locally
This step catches issues that only appear in production mode.

Vite:

Code
npm run preview
CRA:

Code
npx serve -s build
Open the preview URL and run the QA checklist again.

## 5. Commit Your Changes
Use atomic commits with clear messages.

Example:

Code
git add .
git commit -m "feat(ui): add fade-in animation to threshold screen"
## 6. Push to GitHub
Code
git push origin main
## 7. Trigger GitHub Pages Deployment
GitHub will automatically:

Build

Deploy

Publish to your Pages environment

Monitor progress under:
GitHub → Actions → Pages Build and Deployment

## 8. Verify the Live Site
Visit:

Code
https://savarsa530.github.io/sage-focus-dashboard/
Perform:

Hard refresh

Incognito test

Mobile test

Console check

## 9. Tag the Release (Optional)
Code
git tag -a v0.3.0 -m "UI polish + ritual flow update"
git push origin v0.3.0
## 10. Deployment Complete
Your dashboard is live and updated.

🌙 Sage & Steph — Post‑Update QA Checklist
(GitHub Wiki Version)

## 1. Local Build & Load
[ ] App loads with no console errors

[ ] No missing assets (SVGs, audio, images)

[ ] No layout shifts on first paint

[ ] No hydration warnings

## 2. Threshold Screen
[ ] Fade‑in animation triggers smoothly

[ ] Vignette displays correctly

[ ] Micro‑descriptions appear under each option

[ ] Buttons respond instantly

[ ] Transition to next screen is smooth

## 3. Intention Modal
[ ] Modal fades + drifts upward

[ ] Botanical border loads

[ ] Prompt text appears above input

[ ] Input autofocus works

[ ] “Begin Focus” button pulses

[ ] Modal closes cleanly

## 4. Timer
[ ] Timer starts/pauses/resumes correctly

[ ] Breathing animation visible but subtle

[ ] Completion ritual triggers at 0

[ ] Timer does NOT reset on tab switch

[ ] Ambient audio continues uninterrupted

## 5. Task List
[ ] Drag‑and‑drop animation works

[ ] Hover glow appears

[ ] Reorder persists after refresh

[ ] Task counter updates correctly

[ ] Completed tasks clear correctly

## 6. Theme Cohesion
[ ] Accent color consistent across UI

[ ] Shadows match light/dark modes

[ ] Border radii consistent

[ ] No unreadable text in either theme

## 7. Zen Mode
[ ] Blur effect activates smoothly

[ ] Ritual phrase centered

[ ] Background parallax (if added) moves subtly

[ ] Exiting Zen Mode restores clarity

[ ] Timer continues uninterrupted

## 8. Mobile QA
[ ] Buttons have adequate tap targets

[ ] Modal fits screen

[ ] Timer centered

[ ] Task list scrolls smoothly

[ ] No horizontal scrolling

[ ] Theme colors readable

## 9. Performance
[ ] No animation jank

[ ] No console warnings

[ ] No memory leaks

[ ] Ambient audio loops cleanly

[ ] No unnecessary re-renders

## 10. Final Pre‑Deploy
[ ] npm run build succeeds

[ ] Static build preview works

[ ] Only intended files committed

[ ] GitHub Pages deploys cleanly

[ ] Live site loads correctly

[ ] Mobile device test passes