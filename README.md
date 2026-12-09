# Polyglot – Learn Languages Your Way

A multilingual language-learning web app built with plain HTML, CSS and JavaScript. No frameworks, no build step, no server.

**Languages (12):** English, Bengali, Hindi, Korean, Latin, French, Japanese, Spanish, German, Italian, Mandarin Chinese, Russian.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The app: page structure, JavaScript, and the stylesheet (inlined so it works on any host) |
| `style.css` | The same stylesheet as a standalone file, for editing or reuse |
| `render.yaml` | Optional Render static-site settings |
| `README.md` | This guide |

`index.html` is self-contained and runs on its own. If you edit styles, change them in `index.html` (or copy your edited `style.css` back into its `<style>` block) so the two stay in sync.

## How to run

1. Put the files in one folder.
2. Open `index.html` in a modern browser (Chrome or Edge recommended).

An internet connection is optional. It only loads the Google Fonts (Cormorant Garamond and Figtree); without it the app falls back to system fonts.

## Features

- **Register first:** the app opens on a registration page (name, email, password, language, daily goal). "Continue as guest" skips it.
- **Home:** hero, twelve language cards, features, how it works, testimonials, footer.
- **Dashboard:** progress %, lessons completed, streak, level and XP, daily goal, word of the day, recent activity.
- **Lessons:** 12 per language (4 Beginner, 4 Intermediate, 4 Advanced), expandable, each with a key word, example, grammar point, audio and a "mark complete" button.
- **Vocabulary:** 8 words per language across 8 categories, with pronunciation, example sentence, audio, favourites, search and category filter.
- **Grammar:** two rules per language with examples and common mistakes.
- **Speaking:** listen to a sentence, then record yourself and get a match score (speech recognition required).
- **Quiz:** 8 questions per round (multiple choice, reverse, listening, fill-in-the-blank) with explanations and XP.
- **Word match:** a timed matching game with a personal best per language.
- **Gamification:** XP, levels (every 100 XP), streaks, achievement badges, printable certificate (unlocks after 6 lessons in a language).
- **Extras:** notes, compare "Hello" in all twelve languages, light/dark mode, profile settings, reset option.
- **Design:** each language has its own accent colour; the layout is responsive for desktop, tablet and mobile.

## Deploying on Render

1. Put `index.html` (and the other files) in a GitHub repository. `index.html` must be at the folder you publish.
2. In Render choose **New → Static Site** and connect the repository.
3. Leave **Build Command** empty (or `echo done`) and set **Publish Directory** to `.` (the folder that contains `index.html`). If the files are inside a subfolder, use that folder's name, for example `polyglot`.
4. Deploy, then open the `.onrender.com` URL.

**If the page looks broken:**
- Make sure the file is named exactly `index.html` (lowercase, with the `.html` extension).
- Check that the Publish Directory points to the folder that holds `index.html`; a wrong folder gives "Not Found" or an old page.
- Hard-refresh (Ctrl+Shift+R) or use a private window to bypass cached copies.
- Open the browser console (F12) and check for errors.
- Use HTTPS (Render does by default); registration relies on the browser's secure crypto features.

## How progress is saved

Everything (account, XP, streak, favourites, notes, best times, settings) is stored in your browser's `localStorage` under the key `polyglot_v1`. Clearing site data, or using "Reset progress" in Profile, erases it.

## Customising

Open `index.html` and find the `LANGS` object near the top of the script.

- **Add words or grammar:** edit a language's `v` (vocabulary rows: word, meaning, pronunciation, example) and `g` (grammar rows). The quiz, game and lessons read from this data. The quiz and match game expect exactly 8 words per language; keep them at 8 or adjust the code.
- **Change a language's colour:** edit the `LC` object.
- **Change lesson topics:** edit the `TOPICS` array.
- **Change the look:** edit the variables at the top of `style.css`.

## Limitations

- **No backend:** registration is local to one browser. It cannot sync across devices, and there is no login page. The password is stored as a salted SHA-256 hash, which is not a substitute for real authentication.
- **Sample content:** the lesson and vocabulary data is small and meant as a starting point. Lessons for one language reuse the same words and grammar.
- **Speech:** audio uses your browser's installed voices, which vary by device. Latin has no standard voice, so an Italian voice approximates it. Speech recognition works only in Chrome and Edge and needs microphone permission.
- **Testimonials** and the Contact email (`hello@example.com`) are placeholders.

## Ideas for next steps

Flashcards with spaced repetition, a Conversation Mode, a real login with a backend and database, and more vocabulary per language.
