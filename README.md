# Dashboard Action Kit

A Creators Toolbox version: a single-file HTML dashboard starter that keeps read-only actions separate from changes that need a confirmation step.

- Live demo and write-up: https://creatorstoolbox.com/products/ct-dashboard-action-kit
- Hosted starter: https://creatorstoolbox.com/dashboard-action-kit.html

## What it does

The sample is a fictional creator production queue. You can filter it by assignee, due date or both.

- `window.dashboardActions.listQueue({ assignee, dueBy })` returns the matching items and never changes the queue.
- `window.dashboardActions.requestArchive(id)` opens the same confirmation dialog as the Archive button. Nothing is removed until a person confirms.

Refresh the page to restore the sample data.

## Run it

Open `index.html` in any browser. It has no dependencies, no build step and no network calls.

## Credit

Inspired by the public registry from [Panelo UI](https://creatorstoolbox.com/products/panelo-ui). The original project and its authors keep their own credit and licensing. This repository contains our own code and examples.

## License

MIT
