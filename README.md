# QuizCore (Frontend Quiz App)

QuizCore is a simple multi-page **HTML/CSS/JavaScript** quiz application.
Users can:
- See a welcome screen
- Sign in (local only)
- Read instructions
- Answer **10 multiple-choice questions**
- Submit and view their **score**
- Retake or exit

---

## Project Structure

All app files are inside the `frontend/` folder:
- `index.html` – Welcome page
- `signin.html` – Username/password form (front-end only)
- `instruction.html` – Rules and “Start Quiz”
- `quiz.html` – Quiz questions + Submit button
- `result.html` – Displays score + Retake/Exit
- `exit.html` – Exit page
- `style.css` – Styling (layout, buttons, quiz card, result page)
- `script.js` – All JavaScript logic (navigation, scoring, score display)
- `background.mp4` – Background video
- `quiz2 (1).png` – Logo/branding image

---

## How It Works

### Navigation (client-side)
Navigation between pages is handled by JavaScript functions in `frontend/script.js`:
- `quiz()` → goes to `signin.html`
- `check(event)` → validates input not empty, then goes to `instruction.html`
- `start()` → goes to `quiz.html`
- `retake()` → clears stored score and goes back to `instruction.html`
- `exit()` → goes to `exit.html`

### Scoring
On quiz submission, `quizresult()`:
- Reads selected radio answers for `q1` to `q10`
- Adds **10 points per correct answer**
- Saves the final score to `localStorage` under `quizScore`
- Redirects to `result.html`

On the results page, `displayScore()` shows:
- `Your Score is : <score>`

---

## Running the App

Because this project is pure frontend (no build tooling), you can run it by opening files in a browser.

### Option 1 (quick start)
1. Open `frontend/index.html` in your browser.

### Option 2 (recommended for local testing)
Run a simple local server (avoids some browser restrictions with assets):
- VS Code: **Right click** `frontend/index.html` → **Open with Live Server**

---

## Notes / Limitations
- The “Sign in” form does not authenticate users to a backend; it only checks that fields are filled.
- Scoring is stored using `localStorage`, so results are available on `result.html`.

---

## License
MIT (or your chosen license)
