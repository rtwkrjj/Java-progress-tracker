# Java Backend Roadmap Tracker

An interactive eight-month Java backend learning tracker. Mark topics, weekly goals, projects, and checkpoints as complete while the dashboard calculates your overall progress.

## Open The Tracker

- [Open the GitHub repository](https://github.com/rtwkrjj/Java-progress-tracker)
- [Open the tracker on localhost](http://localhost:8000)

## Run Locally

No build step or package installation is required. From this folder, start a static server:

### Python

```powershell
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

### Node.js

```powershell
npx serve . -l 8000
```

Then open [http://localhost:8000](http://localhost:8000).

Opening `index.html` directly also works, but a local server is recommended so browser storage behaves consistently.

## Features

- Eight-month Java backend roadmap with weekly goals and deliverables
- Checklists for Java, Spring, databases, systems, DSA, AI, and deployment
- Overall, monthly, and section-level progress indicators
- Progress saved automatically in the browser with `localStorage`
- Responsive layout for desktop and mobile screens
- Reset control for starting the roadmap again

## Project Structure

```text
.
├── index.html   # Complete tracker UI, roadmap data, and browser logic
└── README.md    # Setup and usage notes
```

## Publish Changes

```powershell
git add .
git commit -m "Describe your change"
git push
```

## License

This project is a personal learning tool.