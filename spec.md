# PourPlan: Concrete & Rebar Takeoff Estimator

## Purpose
PourPlan lets an estimator or small contractor build a project out of several concrete elements (slabs, footings, walls, columns), then calculates concrete to order, truck loads, rebar weight, and total material cost for the whole project. It replaces the repeated hand calculations and messy spreadsheets used for quick takeoffs.

## Users
- Primary user: a construction estimator, project engineer, or small contractor preparing a quick material takeoff or bid.
- To-Do: name one real person (internship supervisor, professor, contractor) who would use this and what they do now.
- What they already know: basic concrete terms (cubic yards, waste, rebar sizes like #4) and how to read dimensions off plans. They do NOT need to know the formulas.

## Platform and structure
- Web app: a single `index.html` hosted on GitHub Pages. No backend, no login.
- Save the current project settings, concrete mix catalog, and elements in browser `localStorage` after each successfully saved change, and restore them when the page loads. Provide a **Reset to example project** button that restores and saves the original example project.
- Files in the repo:
  - `spec.md` (this file)
  - `index.html` (the app)
  - `validation.md` (validation plan and results)
  - `README.md` (what the app is, how to use it, link to live site)
  - `prompts.md` (each member's exported agent chats)

## Screens
1. Project screen (opens first): shows an example project already loaded. Contains the project settings panel, the list of elements as cards (type, dimensions, concrete, rebar), an "Add element" button, and a live Project Summary panel.
2. Add/Edit element form: pick the element type, fill in dimensions and rebar, click Save. The form fields change based on the type chosen.
3. Summary panel (always visible, or below the list on a phone): totals for concrete, trucks, rebar, and cost.
- To-Do: attach a photo of a paper sketch of these screens.

## Inputs

### Project settings
- Project name: text box, 1 to 60 characters, default "Example project"; saved with project settings and included in CSV exports
- Building type: dropdown (Residential home, Commercial building, Concrete tilt-up warehouse), default Residential home
  - Show suggested element types and starting defaults based on this selection.
  - Tilt-up wall panel is available only when Concrete tilt-up warehouse is selected.
  - Residential home: suggest slab, spread footing, and foundation wall.
  - Commercial building: suggest slab, spread footing, foundation wall, and column.
  - Concrete tilt-up warehouse: suggest slab, spread footing, tilt-up wall panel, and column.
- Waste factor (%): number box, 0 to 20, default 5
- Truck capacity (cu yd): number box, 4 to 12, default 10
- Concrete mix catalog: each named mix has:
  - Name: text box, 1 to 40 characters
  - Strength: dropdown, 3,000, 4,000, or 5,000 psi; default 4,000 psi
  - Lightweight: on/off toggle; default off
  - Air-entrained: on/off toggle; default off
  - Price ($/cu yd): number box, $50 to $1,000; planning defaults: $145 for standard 3,000 psi, $150 for standard 4,000 psi, $170 for standard 5,000 psi, $200 for lightweight, and $160 for air-entrained
  - Initial catalog entries are Standard 3,000 psi, Standard 4,000 psi, Standard 5,000 psi, Lightweight, and Air-entrained. These are editable estimates; confirm local prices with a ready-mix supplier.
- Rebar price ($/lb): number box, default 0.85
- Concrete cover (in): number box, 1 to 4, default 3

### Element (all types)
- Name: text box (e.g., "Garage slab")
- Type: dropdown (Slab, Spread footing, Foundation wall, Column); Tilt-up wall panel is additionally available only for Concrete tilt-up warehouse. Suggested types appear first based on building type.
- Quantity: number box, 1 to 500, default 1
- Concrete mix: dropdown of mixes in the project catalog, default Standard 4,000 psi
- Rebar: on/off toggle, plus bar size dropdown (#3 to #8) and spacing (in)

### Slab
- Length (ft), width (ft), thickness (in)
- Rebar: bar size, spacing (in o.c.) each way

### Spread footing
- Length (ft), width (ft), depth (in)
- Rebar: bar size, spacing (in o.c.) each way

### Foundation wall
- Length (ft), height (ft), thickness (in)
- Rebar: bar size, vertical spacing and horizontal spacing (in o.c.), layers (1 or 2)

### Tilt-up wall panel
- Length (ft): number box, 4 to 60, default 20
- Height (ft): number box, 8 to 40, default 20
- Thickness (in): number box, 4 to 12, default 6
- Rebar: bar size, vertical spacing and horizontal spacing (in o.c.), layers (1 or 2)

### Column
- Shape: dropdown (Rectangular, Round)
- Width and depth (in), or diameter (in), and height (ft)
- Rebar: bar size and number of vertical bars (ties are out of scope)

To-Do: have the agent suggest reasonable min/max ranges for every dimension.

## Calculations
Variables: L = length (ft), W = width (ft), H = height (ft), t = thickness or depth (in), d = round column diameter (in), s = rebar spacing (in), s_v and s_h = wall vertical and horizontal spacing (in), c = cover (in), q = quantity, n = vertical bars per column, and w = waste fraction. Convert the entered waste percentage to a fraction (for example, 5% = 0.05); 0 ≤ w ≤ 0.20. V_cf is volume in cubic feet.

### Concrete
- Slab / footing: V_cf = L × W × (t / 12)
- Foundation wall / tilt-up wall panel: V_cf = L × H × (t / 12)
- Rectangular column: V_cf = (width/12) × (depth/12) × H
- Round column: V_cf = π × (d/24)² × H
- Element volume (cu yd) = V_cf × q / 27
- Element order (cu yd) = element volume × (1 + w)
- Project order = sum of unrounded element orders
- Truck loads (project level only) = ceil(project order / truck capacity)

### Rebar (rules, so the agent does not invent its own)
For these takeoff formulas, inset each bar by c at each end; bar length is span − 2c after converting to matching units. For a bar layout across an overall span S (in), require S > 2c and s > 0. Count = ceil((S − 2c) / s) + 1, with bars evenly distributed between the two cover insets. The resulting center-to-center spacing is no greater than s. Use the stated input ranges; concrete dimensions must be positive, quantity q and column bar count n must be positive integers, and truck capacity must be positive. For rebar, require every dimension used as a layout span or bar length to exceed 2c and all entered spacings to be positive. If rebar is off, rebar weight and cost are zero.
- **Slab / footing grid:**
  - Bars parallel to L: count = ceil((W × 12 − 2c) / s) + 1, each length = L − 2c/12
  - Bars parallel to W: count = ceil((L × 12 − 2c) / s) + 1, each length = W − 2c/12
- **Foundation wall / tilt-up wall panel (per layer):**
  - Vertical bars: count = ceil((L × 12 − 2c) / s_v) + 1, each length = H − 2c/12
  - Horizontal bars: count = ceil((H × 12 − 2c) / s_h) + 1, each length = L − 2c/12
  - Multiply by number of layers
- **Column:** n vertical bars, each length = H − 2c/12; total length per column = n × (H − 2c/12)
- Total bar length per element (ft) × q × unit weight (lb/ft) = rebar weight (lb)
- Unit weights (lb/ft): #3 = 0.376, #4 = 0.668, #5 = 1.043, #6 = 1.502, #7 = 2.044, #8 = 2.670

### Cost
- Concrete cost = sum of each element's order (cu yd) × the price of its selected mix ($/cu yd)
- Rebar cost = total rebar weight (lb) × rebar price
- Total = concrete cost + rebar cost
- Use unrounded values for calculations and totals; round only displayed quantities and costs. Consequently, displayed element orders may not add exactly to the displayed project order.

## Outputs
- For each element, show its name, type, quantity, calculated concrete volume (cu yd), concrete order quantity including waste (cu yd), and rebar weight (lb). Keep calculated volume distinct from order quantity.
- Project Summary, large and easy to find: total concrete to order (cu yd), truck loads, total rebar (lb and tons), concrete cost, rebar cost, and total cost. Keep it visible while scrolling on wide screens; place it below the element list in normal page flow on narrow screens.
- Show an element-by-element breakdown with quantities. Use a table on wider screens and stacked cards on phones; avoid horizontal scrolling.
- Provide an **Export CSV** button that downloads the element details and project summary, and a **Print** button whose print stylesheet shows only the project title, elements, and summary in a clean layout.
- A bar chart of concrete by element is optional; prioritize the summary and element details.
- Display concrete volumes and rebar weights to two decimal places, costs to two decimal places, and truck loads as whole loads. Calculate totals using unrounded values.
- Show units with all quantities; format currency with a dollar sign and commas.
## Look and feel
Use a clean, professional style with white cards, consistent spacing, and one construction accent color (orange or blue). Keep the Add element action obvious and the Project Summary easy to find. Use readable text, sufficient contrast, and clear field labels with units. On narrow screens, stack the element cards and put the summary below the list; on wider screens, show the list and summary side by side. On phones, avoid horizontal scrolling and make controls easy to tap. All controls must be keyboard operable with a visible focus indicator. Show validation errors as clear text near the affected fields, not by color alone, and do not calculate invalid inputs. Load the example project from Validation case 4 when the app first opens.

## Validation
Unless a case says otherwise, use cover = 3 in, waste = 5%, truck capacity = 10 cu yd, the Standard 4,000 psi mix at $150/cu yd, and rebar price = $0.85/lb. Calculate with full precision and round displayed quantities and costs to two decimal places.

| # | Inputs | Expected output |
|---|--------|-----------------|
| 1 | Slab 20 ft × 30 ft × 4 in, #4 at 12 in each way | Volume 7.41 cu yd; order 7.78 cu yd; 1,224 ft of bar; **817.63 lb** |
| 2 | 4 spread footings, each 3 ft × 3 ft × 12 in, #4 at 12 in each way | Volume 1.33 cu yd; order 1.40 cu yd; 80 ft of bar; **53.44 lb** |
| 3 | Foundation wall 40 ft long × 10 ft high × 12 in, #5 at 16 in o.c. each way, 1 layer | Volume 14.81 cu yd; order 15.56 cu yd; 31 vertical bars at 15.8 in o.c. and 9 horizontal bars at 14.25 in o.c.; 650 ft of bar; **677.95 lb** |
| 4 | Project with elements 1 + 2 + 3 | Sum unrounded element orders: **24.73 cu yd**; **3 trucks**; rebar **1,549.02 lb**; concrete $3,710.00; rebar $1,316.67; total **$5,026.67** |
| 5 | One rectangular column, 12 in × 18 in × 10 ft, #4, 6 vertical bars; and one round column, 24 in diameter × 10 ft, #5, 8 vertical bars | Rectangular: volume 0.56 cu yd; order 0.58 cu yd; 57 ft of bar; 38.08 lb. Round: volume 1.16 cu yd; order 1.22 cu yd; 76 ft of bar; 79.27 lb. Combined: order **1.81 cu yd**; **1 truck**; rebar **117.34 lb**; concrete $270.76; rebar $99.74; total **$370.50** |
| 6 | Otherwise valid slab, 20 ft × 30 ft × 4 in, with quantity = 0 | Reject the quantity with a field-level validation error; do not save or calculate the invalid element, and leave existing project totals unchanged. |
| 7 | Slab from case 1 with rebar switched off | Volume 7.41 cu yd; order 7.78 cu yd; rebar 0 lb; concrete cost $1,166.67; rebar cost $0.00; total $1,166.67. |

To-Do: each teammate hand-checks one numeric case independently, then compare results.

## Team workflow
Build the app in these six stages. The named owner leads implementation and verification; the other teammates review the handoff before work moves to the next stage. Prior contributions listed here are project setup or specification work, not completed app features.

### Zoe Pratt — Stages 1–2
- Prior work: created the repository layout and blank single-file app shell, and documented the look-and-feel, accessibility, and output requirements.
1. **App shell and project structure:** implement the page layout, responsive project screen, shared project state, and load the example project.
2. **Element editor and input validation:** build the add/edit forms for all element types, accessible controls, field-level errors, and responsive element cards.

### Josh Hansen — Stages 3–4
- Prior work: specified and checked the concrete and rebar formulas, clarified maximum rebar spacing, and expanded the numeric and edge-case validation examples.
3. **Concrete calculation engine:** implement per-element volume, waste-inclusive order quantities, project truck loads, and concrete costs using each element's selected mix.
4. **Rebar calculation engine:** implement cover-aware bar counts and lengths, rebar weight and costs, and verify the calculation and invalid-input cases.

### Ty Dowdle — Stages 5–6
- Prior work: specified building-type suggestions, the concrete mix catalog and element mix selection, conditional tilt-up panels, and the Foundation wall terminology.
5. **Project configuration:** implement building-type suggestions, mix catalog management, per-element mix selection, and tilt-up panel availability rules.
6. **Summary, integration, and release:** connect the interface and calculation engines, implement the project summary and element breakdown, run the full validation and responsive checks, and publish the finished app to GitHub Pages.

## Agent design review
To-Do: after the draft is complete, run the "Read spec.md. Don't write any code..." prompt. Record here the agent's questions and suggestions and what we decided about each.

## Out of scope
- Lap splices, hooks, bends, and rebar waste
- Stirrups and column ties
- Formwork, pump, labor, or equipment costs
- Short-load or delivery fees, or sales tax
- Steel mesh (WWF), post-tension cables, and fibers
- Structural design or code checks (this is a takeoff tool, not a design tool)
- Slopes, openings, and irregular shapes
- User accounts, cloud saving, or exporting to Excel (CSV is the only stretch export)

## Build stages
Complete the stages in order. Each owner implements the stage, checks its acceptance criteria, and hands it off for teammate review. Keep the app as a single `index.html` for GitHub Pages, with no backend.

### Stage 1 — App shell and project state (Zoe Pratt)
- Create the semantic page structure and responsive project screen.
- Define the in-memory project and element data shape; load the example project from Validation case 4.
- **Complete when:** the example project and its project/element areas render at phone and desktop widths.

### Stage 2 — Settings, forms, and element editing (Zoe Pratt)
- Build the project settings controls and add, edit, and remove flows for slabs, spread footings, foundation walls, and columns.
- Show type-appropriate fields, accessible labels and keyboard focus, field-level validation messages, and element cards.
- **Complete when:** valid elements can be added and edited; invalid or incomplete inputs cannot be saved or calculated; forms remain usable at narrow widths.

### Stage 3 — Concrete calculations (Josh Hansen)
- Implement per-element concrete volume, quantity, waste-inclusive order, project order, truck loads, and concrete cost using the selected mix price.
- Keep calculation values unrounded until display and connect the calculation results to the project state.
- **Complete when:** the concrete outputs in Validation cases 1–5 match their expected values, including the combined project totals in case 4.

### Stage 4 — Rebar calculations (Josh Hansen)
- Implement cover-aware bar counts, evenly distributed spacing that does not exceed the requested maximum, bar lengths, wall layers, column bars, unit weights, and rebar costs.
- Treat rebar-off elements as zero rebar weight and cost; prevent invalid quantities, dimensions, and spacings from contributing to calculations.
- **Complete when:** rebar outputs and spacing in Validation cases 1–5 and 7 match their expected values, and case 6 is rejected.

### Stage 5 — Building types and concrete mixes (Ty Dowdle)
- Implement building-type suggestions, the editable mix catalog and prices, per-element mix selection, and the rule that tilt-up wall panels are available only for concrete tilt-up warehouses.
- Add the tilt-up wall panel fields and connect selected mix prices to the concrete calculations.
- **Complete when:** suggested element types, eligibility rules, mix selections, and mix-specific costs behave as specified without removing general project editing.

### Stage 6 — Summary, integration, and release (Ty Dowdle)
- Connect the forms, project configuration, and calculation results. Implement the project summary and element-by-element breakdown; keep the chart optional.
- Check the example project, all seven validation outcomes, responsive layout, keyboard access, and visible text-based errors; then publish the finished single-file app to GitHub Pages.
- **Complete when:** the summary agrees with the documented full-precision totals, the app passes the specified layout and input checks, and the deployed page is usable.
