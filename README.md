# ScaleUp

**Grow your team. Not your chaos.**

ScaleUp is a web app for start-ups growing from 5 to 25 people. It gives a Gen Z team clear roles, goals and feedback, so the company stops depending on its founders.

Built for the Topic 10 Hackathon, challenge **E3 · From 5 to 25: outgrowing the founders**.

## The problem

When a start-up grows from 5 to 25 people, the founders keep doing and deciding everything. New hires don't know who does what or what is expected of them, and the team loses motivation.

## What the app does

One loop of five steps, plus a simulator:

1. **Diagnose** – the team answers 7 questions. The app shows a readiness score from 0 to 100 with the formula on screen, names the three weakest dimensions and the growth crisis the team is in.
2. **Structure** – an org chart with role cards. Flags a manager with more than 7 direct reports, a founder with more than 5 responsibilities, and a department with no lead. Founders delegate tasks with a decision level.
3. **Goals** – up to three company goals, with each person's goals linked underneath. Flags goals with no number or deadline.
4. **Feedback** – a two-minute weekly check-in for each employee, one list of who needs attention, a suggested leadership style per person, and a feedback form (situation, behaviour, impact).
5. **Change plan** – a 12-week plan built from the three weakest dimensions, a wins feed, and a retake of the survey with a before-and-after score.

**Scale Simulator** – try a new structure on a copy of the team, compare today with the simulation, and run four stress tests (founders away for a week, hire 10 people in a month, a key person quits, motivation drops).

**Up for grabs** – employees can ask to take a task off an overloaded founder. A founder dependency score tracks how much of the work still needs a founder.

There are two views, switched in the header: Founder and Employee.

## Management theory inside the app

| Where the user sees it | Theory |
|---|---|
| Diagnose: growth crisis card | Greiner's growth model |
| Diagnose: survey dimension | Psychological safety (Edmondson) |
| Structure: one manager per person, role cards; Simulator: three recommendations | Fayol (division of work, authority, unity of command) |
| Structure: flag above 7 direct reports | Span of control |
| Structure: departments with a lead | Mintzberg's structures |
| Structure: decision levels | RACI |
| Up for grabs | Job crafting (Wrzesniewski and Dutton) |
| Goals: number and deadline check | Goal-setting theory (Locke and Latham) |
| Goals: goal tree | Management by objectives / OKRs (Drucker) |
| Goals: confidence rating | Expectancy theory (Vroom) |
| Feedback: shout-outs and handovers | Two-factor theory (Herzberg) |
| Check-in: rotating question | Self-determination theory (Deci and Ryan) |
| Feedback: attention list | Job characteristics model (Hackman and Oldham) |
| Feedback: suggested style | Situational leadership (Hersey and Blanchard) |
| Feedback: three-field form | SBI feedback model |
| Change plan: three phases | Lewin's change model |
| Change plan: first and last actions, wins feed | Kotter's eight steps |
| Change plan: phase labels | ADKAR |

The Theory page inside the app lists all of these with a one-line explanation.

## How to run it

The app is a single file with no build step.

- Open `index.html` in a browser, or
- Upload the folder to any static host (Netlify, Vercel, GitHub Pages).

## Data

- The app opens with an invented sample start-up, Lumen Labs.
- "Start with my own team" at the bottom of the page replaces it with an empty team and a getting-started guide.
- All data is saved in the visitor's own browser. There are no accounts, no backend and no keys.

## Files

- `index.html` – the whole app (HTML, CSS and JavaScript)
- `_headers`, `_redirects`, `netlify.toml` – Netlify settings
- `robots.txt`

## How it was built

Built with AI assistance (ChatGPT for the first prompt draft, Claude for the code), directed, reviewed and tested by the team. See the build log and AI-use declaration in the hackathon hand-in.
