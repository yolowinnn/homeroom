# Homeroom

A self-paced introduction to nine subjects from US elementary, middle, and high school. Designed for adult learners, Homeroom pairs short lessons with quizzes and spaced review.

[Try Homeroom](https://homeroom-orcin.vercel.app) · [Browse the curriculum](data/manifest.js) · [Review scheduling](js/srs.js)

## Subjects and lessons

- **9 subjects** spanning all three school stages (Elementary K–5, Middle 6–8, High 9–12):
  - 🏛️ Social Studies — US history, civics, the Constitution, geography, economics
  - 📖 English Language Arts — reading, grammar, the American literary canon
  - 🧭 Life Skills & Civic Readiness — money, taxes, US systems, daily etiquette
  - 🔢 Mathematics — counting through calculus
  - 🔬 Science — life / earth / physical → Biology, Chemistry, Physics (NGSS)
  - 🗣️ World Languages — beginner Spanish
  - 💻 Computer Science — digital literacy, safety, intro coding
  - 💪 Health & PE — nutrition, body, mental health, US sports culture
  - 🎨 The Arts — visual art, music theory, American genres (jazz, Broadway)
- **169 lessons**, each with a learning goal, a short readable lesson, key terms, and a 4-question quiz.
- **676 quiz questions** and **898 key terms**.

## Study flow

Choose a lesson, answer four questions, and revisit key terms in a Leitner review deck. Completed lessons count toward a daily streak. The Today tab suggests the next lesson.

For a focus on everyday life in the US, start with Social Studies, English Language Arts, and Life Skills.

## Architecture

Zero-build static site — plain HTML/CSS/JS. Progress is stored in `localStorage` on the device. No backend, no account needed.

```
index.html
css/style.css
data/manifest.js, data/subject_*.js   # the curriculum
js/storage.js, curriculum.js, srs.js   # engine
js/modules/*.js                        # Today / Learn / Lesson / Review / Profile
js/app.js                              # router
```

## Run locally

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

## Deploy (Vercel)

```bash
vercel --prod
```

It's a static site, so no framework settings are needed.
