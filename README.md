# PourPlan

PourPlan is a single-page concrete and rebar takeoff estimator for project planning. It calculates concrete volume and order quantity, truck loads, rebar weight, and estimated material costs.

**Live app:** https://jjhansen12.github.io/team_concrete_estimator/

## Using the app

The app opens with an example project based on Validation case 4. Add or edit elements, choose a building type and concrete mix, and adjust project assumptions to update the takeoff and summary. Input errors appear beside the affected fields.

PourPlan provides planning estimates, not structural design or code checks. Confirm material prices and project requirements with qualified professionals and local suppliers.

## Deployment

The GitHub Actions workflow in `.github/workflows/pages.yml` publishes `index.html` to GitHub Pages whenever changes are pushed to `main`. The app has no build step or backend.
