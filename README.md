# PourPlan

**Concrete and rebar takeoff estimates for small projects.**

PourPlan helps estimate concrete quantities, truck loads, rebar, and material
costs for slabs, spread footings, foundation walls, columns, and tilt-up wall
panels.

## Who it is for

PourPlan is for construction estimators, project engineers, and small
contractors preparing a quick material takeoff or bid. It is a planning aid,
not a structural design or code-checking tool. Confirm dimensions and prices
with qualified professionals and local suppliers.

## Open or run the app

- **Live app:** [Open PourPlan on GitHub Pages](https://jjhansen12.github.io/team_concrete_estimator/)
- **Run locally:** Open [`index.html`](./index.html) in a modern web browser.
  No packages or local server are required.

## How to use PourPlan

1. Start with the example project, or edit its project name and settings. Saving
   the name updates the page title and includes it in the exported CSV.
2. Set concrete waste, truck capacity, concrete cover, and rebar price. You can
   also edit the concrete mix catalog and its planning prices.
3. Use **Add element** to enter a slab, footing, foundation wall, or column.
   Choose its dimensions, quantity, concrete mix, and rebar details. Tilt-up
   wall panels are available for the concrete tilt-up warehouse building type.
4. Edit or remove an element from its card. The project summary updates as you
   make valid changes; field-specific messages explain invalid inputs.
5. Review the project totals and the element-by-element breakdown. Saved
   settings and elements are kept in this browser and restored when you return.
   Use **Reset to example project** to replace them with the original example.
6. Use **Export CSV** to download the element details and project summary, or
   use **Print** for a clean print layout containing the project title, elements,
   and summary.

## Screenshots

Here is the general layout for the website.
<img width="1175" height="602" alt="image" src="https://github.com/user-attachments/assets/94b11328-bfae-41eb-af63-d4614ce0e7a3" />
This image shows the elements you can add for concrete and rebar.
<img width="1036" height="608" alt="image" src="https://github.com/user-attachments/assets/536acff6-0fe9-42d1-ba84-47a69b56ae09" />
Here we can see the features of resetting to the original example, saving settings, and exporting the CSV for the project details.
<img width="715" height="239" alt="image" src="https://github.com/user-attachments/assets/dbbb143e-832f-4ac9-a5b1-f10d5f76d15e" />



## Team contributions

- **Zoe Pratt:** Set up the project structure and responsive app shell; built
  the example project, settings, element forms, and field-level validation.
- **Josh Hansen:** Specified the concrete and rebar formulas and validation
  cases; implemented the concrete and rebar calculation engines.
- **Ty Dowdle:** Specified and implemented building-type suggestions, concrete
  mix management, mix-based pricing, and tilt-up panel rules; worked on final
  integration, validation, and GitHub Pages deployment.

## Resources and data sources

- [GitHub Pages documentation](https://docs.github.com/en/pages)
- [GitHub's Pages deployment action](https://github.com/actions/deploy-pages)
- **Data sources:** PourPlan does not use external data feeds or material-price
  datasets. The built-in mix and rebar prices are editable planning assumptions;
  get current prices from local suppliers.
