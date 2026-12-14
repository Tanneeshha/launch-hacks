# Visualingo

Visualingo is a visual English learning game designed for adult learners. Explore illustrated everyday scenes, describe them through speech or text, and receive an estimated English proficiency level based on the Common European Framework of Reference for Languages (CEFR), ranging from A1 to C2.

Using a deterministic, rule-based scoring engine, Visualingo evaluates vocabulary, grammar signals, and scene coverage to provide transparent assessment and track learning progress.

## What's Inside

- **9 Categories, 36 Scenes** — Airport, Bank, Hospital, Job Interview, Office, Park, Pharmacy, School, and Supermarket, each featuring its own pastel isometric illustration.
- **Three Difficulty Tiers** — Easy, Moderate, and Difficult. The selected tier determines which categories learners can access; scoring remains consistent.
- **Two Scenes Per Round** — Describe two randomly shuffled scenes from the selected category before viewing your results.
- **Speak or Type** — Built-in browser speech recognition with an automatic typing fallback when microphone functionality is unavailable.
- **Instant CEFR Estimate** — Vocabulary matching, grammar signals (connectors, sentence variety, and tense usage), and scene coverage contribute to a composite score mapped to A1–C2, accompanied by plain-language feedback.
- **Progress Tracking** — Completed rounds are saved locally, including dates, categories, scenes, difficulty tiers, estimated levels, scores, responses, and missed bonus vocabulary.
- **Performance Insights** — Review recent sessions and explore a vocabulary-growth chart.
- **Confidence Labels** — Every displayed proficiency level includes a "Based on your last N sessions" label, providing context for the available performance data.

## Application Demo

Try Visualingo here:

https://visualingo-v2.memonnahl4.workers.dev

## Visuals

### 1. Home Page

The main interface introduces learners to Visualingo and its picture-based English learning experience.

![Visualingo Home Page](images/home%20page.jpeg)

### 2. Difficulty Selection

Choose between Easy, Moderate, and Difficult tiers to access different learning categories.

![Difficulty Selection](images/difficulty%20selection.jpeg)

### 3. Scene Selection

Explore everyday categories and select a visual situation for English practice.

![Scene Selection](images/scene%20selection.jpeg)

### 4. Interactive Gameplay

Describe the illustrated scene using speech recognition or text input.

![Visualingo Gameplay](images/gameplay.jpeg)

### 5. Performance Report

Review your assessment results, including your estimated CEFR level, score, and vocabulary feedback.

![User Performance Report](images/user%20based%20performance%20report.jpeg)

### 6. Performance Graph

Track your learning progress and observe vocabulary growth across completed sessions.

![User Performance Graph](images/user%20based%20performance%20graph.jpeg)

## Quick Setup Guide

Follow these steps to run Visualingo locally.

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd visualingo
```

### 2. Install Bun

If Bun is not already installed, install it from:

https://bun.sh/

Check the installation:

```bash
bun --version
```

### 3. Install Dependencies

Use Bun — NOT npm.

```bash
bun install
```

This installs all required packages from `bun.lock`.

### 4. Start the Project

```bash
bun run dev
```

Open the local URL shown in the terminal, usually:

http://localhost:8080

## Important

Do not use:

```bash
npm install
npm run dev
```

This project uses Bun and has a `bun.lock` file.

Always use:

```bash
bun install
bun run dev
```

### If You Already Ran npm install

If npm created or modified `node_modules`, clean it before using Bun:

```powershell
Remove-Item -Recurse -Force node_modules
bun install
bun run dev
```

## Built With

- TanStack Start
- React
- TypeScript
- Tailwind CSS
- Bun

## Project Vision

Make English practice more practical, assessment more transparent, and learning progress easier to understand — one picture at a time.
