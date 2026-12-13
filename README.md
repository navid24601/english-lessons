# Interactive English Learning

A static collection of interactive English lessons. Learners can answer questions, review feedback, and export or share their work.

## Project structure

- `index.html` — the lesson library page.
- `home.js` — builds the lesson list and displays saved progress.
- `lesson.html` — the shared lesson page.
- `lesson.js` — renders activities, checks answers, saves progress, and handles teacher review, export, and sharing.
- `lessons.js` — the lesson catalog: titles, introductions, questions, answer keys, and explanations.
- `style.css` — styles shared by the pages.
- `README.md` — project and authoring documentation.

## How it works

All eleven existing lessons use the shared system: their material lives in `lessons.js`, and `lesson.html` and `lesson.js` display and run them. The home page reads `LESSONS` from `lessons.js` and builds its list automatically. A lesson link opens `lesson.html?id=11` (for example); the shared viewer finds that ID in the catalog and renders its content. The final task is teacher-reviewed writing; preceding tasks are multiple-choice activities. The viewer handles different numbers of tasks and questions.

Lesson 8 reviews the Second Conditional at B2 level. Its teaching note includes a responsive meaning diagram and red, struck-through mistakes. The four tasks cover basic form, concept-checking questions, contextual responses and teacher-reviewed writing. To publish this addition, upload both `lessons.js` and `style.css`; this README update is documentation only.

Lesson 9 combines adjective and verb + preposition collocations with gerunds after prepositions, based on the vocabulary and grammar in the supplied Connectivity 2 extract. Its four shared tasks cover expression meanings, preposition and gerund forms, use in context, and teacher-reviewed writing. The reference covers all ten adjective combinations and seven verb combinations from the extract, plus How about, What about and instead of. It uses the existing viewer, progress storage, feedback, export and styles. To publish lesson 9, upload `lessons.js`; upload `README.md` as well to keep the repository documentation current. No new HTML or CSS files are needed.

Progress and teacher reviews are stored in the learner's browser, tied to the site's origin and the lesson ID. They are not stored in the GitHub repository or synchronized between devices. The Markdown export includes saved attempts and drafts, answer keys, explanations, and available teacher feedback. Native file sharing is used where supported; otherwise the file is downloaded.

Lesson 10 teaches basic complex sentences at B1 level. Its opening reference uses lists, two tables and two responsive clause diagrams. It covers common reason, contrast, time and condition clauses, plus identifying relative clauses with who, which, that and where. Four tasks include 22 automatically scored questions and three short teacher-reviewed writing responses in Task 4. It uses the existing lesson viewer, feedback, retries, saved progress, review and Markdown export. To publish lesson 10, upload `lessons.js` and `style.css`. Upload `README.md` as well to keep the repository documentation current. The home page lists it automatically at `lesson.html?id=10`; no new HTML file is needed.

Lesson 11 reviews Work vocabulary at B1+-B2 level. Its sole source for the material and target collocations is the supplied two-page PDF extract from English Collocations in Use Intermediate, Unit 30: Work (pages 64-65). An optional vocabulary reference groups jobs, careers and work, job adverts, and workplace duties. Four tasks cover meaning, collocation completion, workplace situations, and teacher-reviewed writing in Task 4. There are 28 automatically scored choices and three writing responses. Examples and practice situations are newly written using the source vocabulary. The lesson uses the existing viewer, styles, scoring, retries, saved progress, review and Markdown export. To publish lesson 11, upload `lessons.js`; upload `README.md` as well to keep the repository documentation current. The home page lists it automatically at `lesson.html?id=11`. No new HTML, CSS or runtime files are needed.

## Add a lesson and update GitHub Pages

For a new lesson using the existing activity format, **only update and push `lessons.js`** to the branch and folder configured as the GitHub Pages source. GitHub Pages will publish the updated file; the home page will list the new lesson automatically. You do not need to update `index.html` or create lesson-specific HTML, app, or home files. Allow a little time for the Pages deployment to finish, then check the live lesson.

In `lessons.js`, add an object to the `LESSONS` array, using an existing lesson as an example:

1. Give it a unique numeric `id`, a `title`, a short `description`, and an `intro` containing introductory HTML. Keep existing IDs unchanged so saved progress stays associated with the right lesson.
2. Add its `tasks`. Multiple-choice items have a `prompt` and `parts`; each part has `options`, a zero-based `answer`, and an `explanation`. The final task contains writing items with a `prompt`, `criterion`, and `model`.
3. Test the lesson, including answer checking and writing review, before pushing it.

If a lesson needs a new type of activity or a change to the shared design, update the relevant shared code or styles too.

