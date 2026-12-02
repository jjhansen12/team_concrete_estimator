# PourPlan: Concrete & Rebar Takeoff Estimator

## Purpose
PourPlan lets an estimator or small contractor build a project out of several concrete elements (slabs, footings, walls, columns), then calculates concrete to order, truck loads, rebar weight, and total material cost for the whole project. It replaces the repeated hand calculations and messy spreadsheets used for quick takeoffs.

## Users
- Primary user: a construction estimator, project engineer, or small contractor preparing a quick material takeoff or bid.
- To-Do: name one real person (internship supervisor, professor, contractor) who would use this and what they do now.
- What they already know: basic concrete terms (cubic yards, waste, rebar sizes like #4) and how to read dimensions off plans. They do NOT need to know the formulas.

## Platform and structure
- Web app: a single `index.html` hosted on GitHub Pages. No backend, no login.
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
- Waste factor (%): number box, 0 to 20, default 5
- Truck capacity (cu yd): number box, 4 to 12, default 10
- Concrete price ($/cu yd): number box, default 150
- Rebar price ($/lb): number box, default 0.85
- Concrete cover (in): number box, 1 to 4, default 3

### Element (all types)
- Name: text box (e.g., "Garage slab")
- Type: dropdown (Slab, Spread footing, Wall, Column)
- Quantity: number box, 1 to 500, default 1
- Rebar: on/off toggle, plus bar size dropdown (#3 to #8) and spacing (in)

### Slab
- Length (ft), width (ft), thickness (in)
- Rebar: bar size, spacing (in o.c.) each way

### Spread footing
- Length (ft), width (ft), depth (in)
- Rebar: bar size, spacing (in o.c.) each way

### Wall
- Length (ft), height (ft), thickness (in)
- Rebar: bar size, vertical spacing and horizontal spacing (in o.c.), layers (1 or 2)

### Column
- Shape: dropdown (Rectangular, Round)
- Width and depth (in), or diameter (in), and height (ft)
- Rebar: bar size and number of vertical bars (ties are out of scope)

To-Do: have the agent suggest reasonable min/max ranges for every dimension.

## Calculations
Variables: L = length (ft), W = width (ft), H = height (ft), t = thickness or depth (in), s = rebar spacing (in), c = cover (in), q = quantity, w = waste fraction.

### Concrete
- Slab / footing: V_cf = L × W × (t / 12)
- Wall: V_cf = L × H × (t / 12)
- Rectangular column: V_cf = (width/12) × (depth/12) × H
- Round column: V_cf = π × (d/24)² × H
- Element volume (cu yd) = V_cf × q / 27
- Element order (cu yd) = element volume × (1 + w)
- Project order = sum of element orders
- Truck loads (project level only) = ceil(project order / truck capacity)

### Rebar (rules, so the agent does not invent its own)
Bars are shortened by 2c on each end (cover). Number of bars = floor(span / spacing) + 1.
- **Slab / footing grid:**
  - Bars parallel to L: count = floor(W × 12 / s) + 1, each length = L − 2c/12
  - Bars parallel to W: count = floor(L × 12 / s) + 1, each length = W − 2c/12
- **Wall (per layer):**
  - Vertical bars: count = floor(L × 12 / s_v) + 1, each length = H − 2c/12
  - Horizontal bars: count = floor(H × 12 / s_h) + 1, each length = L − 2c/12
  - Multiply by number of layers
- **Column:** n vertical bars, each length = H − 2c/12
- Total bar length (ft) × q × unit weight (lb/ft) = rebar weight (lb)
- Unit weights (lb/ft): #3 = 0.376, #4 = 0.668, #5 = 1.043, #6 = 1.502, #7 = 2.044, #8 = 2.670

### Cost
- Concrete cost = project order (cu yd) × concrete price
- Rebar cost = total rebar weight (lb) × rebar price
- Total = concrete cost + rebar cost

## Outputs
- For each element, show its name, type, quantity, calculated concrete volume (cu yd), concrete order quantity including waste (cu yd), and rebar weight (lb). Keep calculated volume distinct from order quantity.
- Project Summary, large and easy to find: total concrete to order (cu yd), truck loads, total rebar (lb and tons), concrete cost, rebar cost, and total cost.
- Show an element-by-element breakdown with quantities. Use a table on wider screens and stacked cards on phones; avoid horizontal scrolling.
- A bar chart of concrete by element is optional; prioritize the summary and element details.
- Display concrete volumes and rebar weights to two decimal places, costs to two decimal places, and truck loads as whole loads. Calculate totals using unrounded values.
- Show units with all quantities; format currency with a dollar sign and commas.
- To-Do (stretch): download the summary as CSV

## Look and feel
Use a clean, professional style with white cards, consistent spacing, and one construction accent color (orange or blue). Keep the Add element action obvious and the Project Summary easy to find. Use readable text, sufficient contrast, and clear field labels with units. On narrow screens, stack the element cards and put the summary below the list; on wider screens, show the list and summary side by side. On phones, avoid horizontal scrolling and make controls easy to tap. All controls must be keyboard operable with a visible focus indicator. Show validation errors as clear text near the affected fields, not by color alone, and do not calculate invalid inputs. Load the example project from Validation case 4 when the app first opens.

## Validation
All cases use cover = 3 in, waste = 5%, truck = 10 cu yd, concrete $150/cu yd, rebar $0.85/lb.

| # | Inputs | Expected output |
|---|--------|-----------------|
| 1 | Slab 20 ft × 30 ft × 4 in, #4 at 12 in each way | Volume 7.41 cu yd; order 7.78 cu yd; 1,224 ft of bar; **817.63 lb** |
| 2 | 4 spread footings, each 3 ft × 3 ft × 12 in, #4 at 12 in each way | Volume 1.33 cu yd; order 1.40 cu yd; 80 ft of bar; **53.44 lb** |
| 3 | Wall 40 ft long × 10 ft high × 12 in, #5 at 16 in o.c. each way, 1 layer | Volume 14.81 cu yd; order 15.56 cu yd; 610.5 ft of bar; **636.75 lb** |
| 4 | Project with elements 1 + 2 + 3 | Order **24.73 cu yd**; **3 trucks**; rebar **1,507.82 lb**; concrete $3,710.00; rebar $1,281.65; total **$4,991.65** |

To-Do: each teammate hand-checks one case independently, then we compare. Add an edge case (e.g., quantity = 0 or blank field) and a column case.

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
