# scoreYou

**How well do you really use AI?** scoreYou is a book-style web app that tests what people can actually do with AI, not how confident they sound. It has a quiz, a prompt-writing lab that scores your prompts automatically, and a token and cost clinic that shows what your prompts cost and whether they need fine-tuning. Everyone gets an instant report card and a question-by-question review.

It is a single HTML file. There is nothing to install, no backend and no account. Open it in a browser and it works.

![The scoreYou book cover](screenshots/01-cover.png)

---

## Why it exists

Almost everyone says they are good at AI. Plugins, skills and "golden prompts" are easy to name-drop and hard to use well. scoreYou separates the two by asking people to make real choices and write real prompts, then showing them exactly where they stand.

**It is useful for**

- **Teams and trainers** who want a quick, honest read on how people on the team use AI before running a workshop.
- **Hiring and screening conversations** as one input, alongside a live task. See [Limitations](#limitations).
- **Learners** who want a map of what to study next, with tips tied to every miss.
- **Anyone paying an AI bill** who wants to know if their prompts are lean or wasteful.

---

## The three chapters

After opening the book and entering a name, the person chooses which chapter to sit. They can come back and sit the others, and every score is kept on the contents page.

![Contents page with three chapters](screenshots/03-contents.png)

| | Chapter | What the person does | Scored by |
|---|---|---|---|
| **I** | **The Quiz** | 20 multiple-choice scenarios across prompting, technique, tools, verification and judgement | Right or wrong, 5 marks each |
| **II** | **Prompt Lab** | 4 real problem statements. Write the prompt you would give an AI | Automatic checklist of what a strong prompt contains |
| **III** | **Token & Cost Clinic** | 6 cost questions, then paste your own prompts to see tokens, cost and an efficiency verdict | 30% questions, 70% prompt efficiency |

### I. The Quiz

Twenty scenario questions in five chapters: **Prompting, Technique, Tools, Verification, Judgement**. They test habits, not trivia. For example, what to do when a chat starts ignoring earlier decisions, what to check before installing a plugin, and how to respond to a web page that tells the AI to ignore its user.

![A quiz question with the question map](screenshots/04-quiz-question.png)

### II. Prompt Lab

Four problem statements:

1. **The price rise:** a bakery message to regular customers
2. **Repair a weak prompt:** fix "Act as an expert. Analyse our sales and tell me what to do. Be very accurate!!!"
3. **Emails into data:** extract fields from support emails into something a script can read
4. **Brief the busy CEO:** summarise a 40-page policy for a five-minute decision

Each prompt is checked for the elements a strong prompt carries, such as context, audience, goal, tone, format, limits, allowed values and what to do when data is missing. The review shows which were found, which were missed, and a model prompt to compare against.

![Writing a prompt in the Prompt Lab](screenshots/08-prompt-lab.png)

### III. Token & Cost Clinic

Six questions on what AI really costs (re-sent chat history, output pricing, prompt caching, model sizing, bounding replies, and sending only what is needed). Then the **prompt analyser**: paste one or two real prompts and see, live:

- estimated **tokens**
- **cost per call and per month**, with your own rates, reply length, extra context and call volume
- an **efficiency score** from 0 to 100 with a verdict from *Well optimised* to *Needs a rewrite*
- specific findings: filler words, repeated sentences, shouting in capitals, missing format, limits or context
- a **trimmed draft** with the tokens and money it would save, and a button to use it

![The prompt analyser showing tokens, findings and monthly cost](screenshots/11-cost-clinic.png)

---

## How it works

### 1. Open the book and say your name

A leather-bound cover opens on the first page, which asks for a name. Everything after that is personalised to the person, from the encouragement under each question to the final report.

![The book opens to a welcome page and a name field](screenshots/02-book-open.png)

### 2. Take it at your own pace

There is no timer and no assessor. A question map in the top-right corner shows progress, colour-coded:

| Colour | Meaning |
|---|---|
| Green | Answered |
| Amber with a flag | Marked for review, not yet answered |
| Purple with a flag | Answered and marked for review |
| Plain | Not attempted |

People can skip anything, clear an answer, jump to any question, and submit at any time. Keyboard shortcuts: `←` `→` to move, `1`-`4` to pick an option.

![Submit dialog showing unattempted and flagged counts](screenshots/05-submit-dialog.png)

### 3. Get the score immediately

Submitting shows a **report card** at once: an animated score ring, a level (Beginner, Developing, Proficient, Expert), a level scale, counts of correct, partial, incorrect and skipped items, a skill radar, the strongest and weakest areas, and an answer sheet where every item is colour-coded.

![Report card for the quiz](screenshots/06-report-card.png)

### 4. Review one question at a time

From the report card, **Review your answers** (or **Only what needs attention**) opens a detailed analysis, one item per page. Tap any box on the answer sheet or any skill bar to jump straight there.

For quiz and cost questions it shows every option with *Your answer* and *Best answer* marked, the key idea, what to remember, and time spent. For prompts it shows a mark-by-mark checklist and a model prompt. The review map has filters for **All**, **Needs attention** and **Marked**.

![Reviewing a question the person got wrong](screenshots/07-review-question.png)

![Reviewing a prompt: checklist, score and a model answer](screenshots/10-review-prompt.png)

### 5. Build your scoreYou card

Each chapter has its own accent colour (burgundy, teal and bronze) and score. When all three are done, the contents page shows them side by side with an overall score.

![Contents page showing scores for completed chapters](screenshots/13-contents-with-scores.png)

---

## More screenshots

**Prompt Lab report**

![Prompt Lab report card](screenshots/09-lab-report.png)

**Token & Cost Clinic report**

![Cost Clinic report card](screenshots/12-cost-report.png)

**Phone**, laid out for small screens, with the question map moved to the top:

<p>
<img src="screenshots/14-mobile-contents.png" width="250" alt="Mobile contents">
<img src="screenshots/15-mobile-question.png" width="250" alt="Mobile question">
<img src="screenshots/16-mobile-report.png" width="250" alt="Mobile report card">
</p>

**Dark mode** follows the device setting automatically.

![Report card in dark mode](screenshots/17-dark-report.png)

---

## Scoring in detail

### Levels

| Score | Level |
|---|---|
| 85 to 100 | Expert |
| 70 to 84 | Proficient |
| 50 to 69 | Developing |
| 0 to 49 | Beginner |

### The Quiz

Each correct answer scores 5 marks, for 100 in total. Skipped and wrong answers score zero.

### Prompt Lab

Each problem has a weighted checklist, for example for *Emails into data*:

| Element | Marks |
|---|---|
| Names the fields to extract | 4 |
| Demands a strict format (JSON or similar) | 4 |
| Limits the allowed values | 3 |
| Says what to do when data is missing | 3 |
| Forbids extra text | 3 |
| Gives an example | 3 |

Marks are added up across the four problems and scaled to 100. A prompt under a minimum word count scores zero on the checklist.

### Token & Cost Clinic

`score = (correct cost questions × 5) + (average prompt efficiency × 0.7)`

**Prompt efficiency** starts at 100 and loses points for:

| Problem | Max penalty |
|---|---|
| Filler such as "please", "very", "I would like you to", generic "act as a world-class..." lines | 35 |
| Repeated sentences | 20 |
| Capital-letter shouting and `!!!` | 10 |
| Too thin (under 8 words), or missing format, limits or context | up to 27 |
| A long wall of text with no structure | 8 |

Verdicts: **80+ Well optimised**, **60+ Mostly efficient**, **40+ Needs fine-tuning**, below 40 **Needs a rewrite**.

Leanness is not the goal on its own. A prompt that is too thin is penalised, because retries cost more than a few extra tokens of context.

---

## Run it

**Locally:** download `index.html` and double-click it.

**GitHub Pages:** go to *Settings → Pages*, choose the `main` branch and root folder, and your copy is live at `https://<your-username>.github.io/<repo-name>/`.

No build step, no dependencies, no network calls.

## Customise it

Everything lives in `index.html`. Near the top of the script you will find the content as plain JavaScript data:

| Constant | What it holds |
|---|---|
| `Q` | The 20 quiz questions: `[category, question, correct, wrong, wrong, wrong, why]`. The correct answer is always first; options are shuffled on screen |
| `COST_Q` | The 6 cost questions, same format |
| `PROBLEMS` | The Prompt Lab problems with their weighted checklists (regex or function per element) |
| `MODELS` | The model prompt shown in review for each problem |
| `TIERS` | The illustrative model price tiers used by the cost calculator |
| `FILL` | The filler phrases the analyser looks for and trims |
| `ASM` | Chapter names and descriptions |

Add a question by adding a row to `Q`. To change the colours, edit the CSS variables at the top of the file.

## Privacy

Everything runs in the browser. Nothing is sent anywhere. Progress is kept in `sessionStorage` only so a refresh does not lose it, and it clears when the tab closes. Prompts pasted into the clinic never leave the page.

## Limitations

- **It is not proctored.** The answers are visible in the page source, and nothing stops someone using another device. Treat it as a conversation starter, not a certificate.
- **Prompt scoring is a structural check.** It looks for the elements of a good prompt. It cannot judge wit, style or whether a prompt would really work, and a well-written prompt in unusual wording can miss a check.
- **Token counts are estimates**, usually within about 15% for English. Other scripts use more tokens than shown.
- **Prices are illustrative.** The small, mid-size and large tiers are examples, not any provider's real rates. Enter your own in *Cost settings*. The ₹ rate is also an editable assumption.
- **Results are not saved** between sessions or shared between people. Print to PDF from the report card to keep one.

## Ideas for later

- Optional export of results as a file
- More problem statements by role (developers, marketers, support, students)
- A "sure but wrong" confidence mode
- Per-option explanations for every wrong answer
- Translations

## Project structure

```
scoreYou/
├── index.html          the whole app
├── README.md
└── screenshots/        images used in this file
```

## Contributing

Issues and pull requests are welcome, especially new questions, problem statements and rubrics. Keep the single-file, no-dependency design.

## License

Add a license file of your choice. [MIT](https://choosealicense.com/licenses/mit/) is a common default for a project like this.
