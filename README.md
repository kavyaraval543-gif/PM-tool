# PM Tool

An early project-tracking prototype: create projects, add tasks with deadlines and notes, and see progress and due dates at a glance, synced live through Firebase.

**Status:** early prototype · a fresh clone needs one extra install step (see [Run it locally](#run-it-locally)) · no login · no tests

## Overview

The app is a single dashboard. Each project has a name, a manager and a deadline, and holds a checklist of tasks. Changes appear immediately because the data is stored in Cloud Firestore and the page listens for updates.

**Intended user:** a project manager who wants one place to see what is due and how far each project has got.

## What is implemented

- Create and delete projects, with a name, manager and deadline.
- Add tasks to a project, tick them off, and keep notes on each task.
- A progress bar per project, based on completed tasks.
- Deadline colour-coding on tasks, so due-soon and finished work stand out.
- Browser notifications for tasks due within the next three days (the browser asks for permission).
- A "mark project as completed" confirmation.
- Live sync across tabs and devices through Firestore.

## Tech stack

React 18, Vite, plain CSS, Firebase (Cloud Firestore).

## Run it locally

```bash
npm install
npm install firebase    # needed: the code imports Firebase, but it is not yet listed in package.json
npm run dev
```

The app talks to the Firebase project configured in `src/firebase.js`. To use your own, create a Firebase project, enable Cloud Firestore, and replace the config object there.

### Configuration

There is no `.env` file. The Firebase web config is written directly in `src/firebase.js`. Firebase web keys are identifiers rather than secrets, so access is controlled by your **Firestore security rules**, which are not part of this repository. Set them before storing real data.

## Limitations and next steps

- `firebase` is imported by the code but missing from `package.json`, so `npm run build` fails on a fresh clone until it is installed.
- No authentication, so anyone who can reach the database rules can read and write projects.
- No tests, no roles or assignees, and one flat list of projects.
- The whole interface lives in a single large component (`src/App.jsx`).
- Next: declare the dependency, add sign-in and Firestore rules, and split the interface into components.
