# AGENT.md
# SAMUDRA-X — PSS07 Dynamic Multi-Objective Ship Voyage Optimizer

## 0. PURPOSE OF THIS FILE

This file is the master context and architecture brief for any AI coding/design agent working on this project.

Treat this document as the current source of truth for the prototype direction unless the project owner explicitly changes a requirement.

The goal is NOT to build a giant maritime ERP. The goal is to build a small, technically credible, visually strong Smart India Hackathon (SIH) prototype for problem statement PSS07:

> Development of a versatile and fast algorithm for the optimal ship routing.

The prototype must demonstrate routing intelligence clearly within a 2–3 minute SIH-style demo.

---

# 1. PROBLEM STATEMENT — PSS07

Most goods are transported by shipping, which depends heavily on fossil fuels. Fuel expenditure makes fuel-efficient routing important.

However, a route that minimizes fuel may not be safe or fast. Therefore, ship routing may need to optimize multiple objectives such as:

- Fuel consumption
- Travel time
- Safety / weather risk
- Passenger/cargo/crew safety and comfort where relevant
- Environmental effects
- Ship-specific characteristics

The PSS07 statement emphasizes that ship motion and routing are affected by:

- Surface winds
- Ocean currents
- Waves
- Ship design
- Ship drift characteristics
- Changing weather conditions

The optimal route should therefore continually evolve as conditions change.

The expected solution is identification of a versatile optimization method and development of a reasonably fast algorithm, preferably using an open-source language such as Python.

The target geographical context is voyages between ports in the Indian Ocean.

---

# 2. PRODUCT VISION

## Product Name

Working name:

SAMUDRA-X

Subtitle:

Dynamic Multi-Objective Ship Voyage Optimizer

Tagline:

Plan Smart. Sail Safe. Adapt Continuously.

The name is not locked. The product concept is.

## Core Product Message

We are NOT building:

"A dashboard that shows ships."

We ARE building:

"A dynamic maritime voyage optimization system that determines the best route for a particular ship by considering fuel, time, safety and changing ocean/environmental conditions, and can adapt the voyage when those conditions change."

A judge should understand this within approximately 30 seconds.

---

# 3. PRIMARY PRODUCT QUESTION

The system must answer:

"For this particular ship, between these two Indian Ocean ports, considering fuel, time, safety and changing ocean conditions, what is the best route, and should the route change during the voyage?"

This question should guide all product and engineering decisions.

---

# 4. PROJECT SCOPE

## Prototype philosophy

Build SMALL BUT POWERFUL.

Prioritize:

1. Strong PSS07 alignment
2. Technical depth
3. Real-world usefulness
4. Differentiation from previous solutions
5. Strong SIH judge demonstration
6. Realistic buildability

Do not expand into unrelated maritime management functionality.

## Explicitly OUT OF SCOPE for the first prototype

Do NOT prioritize:

- Full fleet management
- Multiple separate user dashboards
- Authentication
- Complete port ERP
- Warehouse management
- Crane management
- Container management
- Full emergency management
- Real GPS hardware integration
- Full AIS infrastructure
- Large enterprise backend
- Dozens of screens
- Billing
- Crew management
- Port operations ERP

These can be future extensions.

---

# 5. FINAL FEATURE SET

The combined concept takes the strongest technical ideas from two reference directions:

A. Algorithm-heavy SamudraPath/PSS07 reference:
- Theta* path generation
- NSGA-II
- Pareto optimization
- Ship parameters
- Environmental raster/grid
- Wind
- Waves
- Risk
- Route metrics
- Weighted optimization

B. Product/demo-focused PSS07 prototype:
- Ship selection
- Port-to-port planning
- User-controlled Fuel/Time/Safety priorities
- Multiple route comparison
- Explainable route selection
- Dynamic weather rerouting
- Best departure time
- Cargo deadline awareness

Do not blindly copy either reference. Combine the useful ideas into a focused prototype.

---

# 6. FEATURE CLASSIFICATION

Whenever proposing a new feature, classify it as exactly one of:

1. CORE PSS07 REQUIREMENT
2. INSPIRED BY PREVIOUS SOLUTIONS
3. OUR DIFFERENTIATOR
4. OPTIONAL/FUTURE FEATURE

Do not add features silently.

---

# 7. CORE FEATURES — MUST HAVE

## 7.1 Ship-Aware Routing

The user selects a vessel before route planning.

Ship attributes may include:

- Ship name
- Ship type
- Length
- Beam
- Draft
- Displacement
- Cruising/normal speed
- Maximum speed
- Fuel capacity
- Fuel consumption
- SFOC — Specific Fuel Oil Consumption
- Efficiency
- Other routing-relevant characteristics

Reason:

The same geographic voyage should not necessarily produce the same optimal route for every ship.

Different ship types, dimensions, draft, speed, displacement, efficiency and environmental response can influence route evaluation.

Classification:
CORE PSS07 REQUIREMENT

---

## 7.2 Port A → Port B Voyage Planning

Example:

FROM:
Mumbai Port

TO:
Singapore Port

SHIP:
MV Bharat

The user can define:

- Origin port
- Destination port
- Ship
- Cargo
- Cargo deadline
- Departure time/window
- Optimization priorities

The route must NOT simply be the geographic shortest path.

Classification:
CORE PSS07 REQUIREMENT

---

## 7.3 Multi-Objective Optimization

Primary objectives:

- Minimize fuel
- Minimize travel time
- Minimize safety/environmental risk

Conceptual objective:

minimize [Fuel(Route), Time(Route), Risk(Route)]

The system should support user preferences such as:

Fuel = 35%
Time = 25%
Safety = 40%

These weights represent user preference/decision making.

Important:
NSGA-II should be treated as the core multi-objective optimization method. Weighted optimization may be used as a preference/selection layer rather than pretending it replaces the Pareto algorithm.

Classification:
CORE PSS07 REQUIREMENT

---

## 7.4 Environmental / Ocean-Aware Routing

Environmental factors must affect route evaluation. They must NOT be merely dashboard decorations.

Inputs can include:

### Wind
- Speed
- Direction

### Waves
- Height
- Direction

### Ocean currents
- Speed
- Direction

### Weather
- General conditions
- Storm/risk zones

### Risk
- Environmental risk
- Optional piracy/risk maps

Example:

Route A:
- Fuel: Low
- Time: 3.5 days
- Weather Risk: HIGH

Route B:
- Fuel: Medium
- Time: 3.8 days
- Weather Risk: LOW

A safety-prioritized configuration may select Route B.

Classification:
CORE PSS07 REQUIREMENT

---

# 8. ROUTING ALGORITHM ARCHITECTURE

The recommended technical pipeline is:

SHIP + PORTS + ENVIRONMENT
        |
        v
NAVIGATION GRID / ROUTE SPACE
        |
        v
THETA* BASELINE PATH GENERATION
        |
        v
CANDIDATE ROUTES
        |
        v
SHIP + ENVIRONMENT ROUTE EVALUATION
        |
        +-------------------+
        |        |          |
        v        v          v
      FUEL     TIME       RISK
        |        |          |
        +--------+----------+
                 |
                 v
              NSGA-II
                 |
                 v
            PARETO FRONT
                 |
                 v
      USER PREFERENCE / CONSTRAINTS
                 |
                 v
        RECOMMENDED ROUTE
                 |
                 v
        LIVE VOYAGE MONITOR
                 |
                 v
       ENVIRONMENTAL CHANGE
                 |
                 v
          RISK RE-EVALUATION
                 |
                 v
            RE-OPTIMIZE
                 |
                 v
          NEW ROUTE

---

# 9. THETA* — ROLE

Theta* is the baseline/initial route generation component.

Its responsibilities:

- Work on a navigation grid
- Identify navigable and blocked cells
- Avoid land/blocked regions
- Generate feasible baseline paths
- Provide initial candidate routes for optimization

Theta* is NOT the complete optimization algorithm.

Classification:
INSPIRED BY PREVIOUS SOLUTIONS / TECHNICAL CORE

---

# 10. NSGA-II — ROLE

NSGA-II is the primary multi-objective optimization engine.

Responsibilities:

- Population initialization
- Route representation
- Fitness evaluation
- Selection
- Crossover
- Mutation
- Non-dominated sorting
- Pareto-front generation
- Candidate route evolution

Configurable parameters may include:

- Population size
- Number of generations
- Crossover probability
- Mutation parameters

The system should avoid presenting NSGA-II as a black box.

Show at least high-level optimization status and results.

Classification:
CORE PSS07 REQUIREMENT + INSPIRED BY PREVIOUS SOLUTIONS

---

# 11. ROUTE OBJECTIVES

Every candidate route should have metrics such as:

- Fuel consumption
- Travel time / ETA
- Safety/risk score
- Route geometry / waypoints
- Deadline status
- Overall decision score if a preference layer is applied

Conceptual formulas:

Fuel:
F(R) = sum of fuel cost across route segments

Time:
T(R) = sum of segment distance / effective speed

Risk:
RISK(R) = aggregated environmental/risk exposure across route segments

Environmental effects should influence segment-level evaluation.

Example conceptual relationships:

Wind
 -> effective speed
 -> travel time
 -> fuel

Waves
 -> resistance / risk
 -> fuel + safety

Current
 -> effective speed
 -> time + fuel

Do not claim scientific accuracy beyond the implemented model. If the prototype uses simplified physics, state that clearly.

---

# 12. PARETO ROUTES

Do NOT return only one route.

Generate approximately 3–5 useful candidate routes from the Pareto/non-dominated set.

Example:

ROUTE A
Fuel: 1,180 t
ETA: 4.2 days
Safety: 72
Deadline: FAILED

ROUTE B
Fuel: 1,240 t
ETA: 3.8 days
Safety: 94
Deadline: SATISFIED
RECOMMENDED

ROUTE C
Fuel: 1,350 t
ETA: 3.2 days
Safety: 81
Deadline: SATISFIED BUT RISKIER

The user should be able to understand trade-offs.

Classification:
CORE PSS07 REQUIREMENT / INSPIRED BY PREVIOUS SOLUTIONS

---

# 13. EXPLAINABLE ROUTE RECOMMENDATION

The system must explain WHY a route was selected.

Example:

"Route B is recommended because it provides the best balance between safety, fuel consumption and voyage time for the selected vessel while satisfying the cargo deadline."

More detailed explanation may include:

- Lower weather risk
- Acceptable fuel cost
- Acceptable ETA
- Meets cargo deadline
- Avoids high-wave region
- Suitable for vessel characteristics

Do not claim explainable AI unless an actual explainability method is implemented. This is rule-based/metric-based explanation unless otherwise specified.

Classification:
OUR DIFFERENTIATOR

---

# 14. DYNAMIC REROUTING — MAJOR WOW FEATURE

This is one of the most important prototype demonstrations.

Initial state:

Route B = optimal

During simulated voyage:

A storm / high-wave condition appears on the current route.

System:

1. Detects environmental change
2. Recalculates risk
3. Marks current route as higher risk
4. Shows "CURRENT ROUTE RISK INCREASED"
5. Shows "RE-OPTIMIZING..."
6. Re-runs route evaluation/optimization
7. Generates new candidate routes
8. Selects new recommended route
9. Updates map
10. Compares old vs new route
11. Explains why route changed

Example:

OLD ROUTE
Fuel: 1,240 t
ETA: 3.6 days
Safety: 68

NEW ROUTE
Fuel: 1,270 t
ETA: 3.8 days
Safety: 96

Explanation:

"Route changed because deteriorating weather conditions increased the safety risk on the original route."

Core message:

THE OPTIMAL ROUTE IS NOT STATIC.

Classification:
OUR DIFFERENTIATOR, strongly aligned with PSS07

---

# 15. BEST DEPARTURE TIME

The system can evaluate different departure windows.

Example:

DEPART NOW
Fuel: 1,300 t
Risk: Medium

DEPART +6 HOURS
Fuel: 1,260 t
Risk: Low

DEPART +12 HOURS
Fuel: 1,220 t
Risk: Low

Recommended:
Depart approximately +12 hours.

Reason:
Predicted wind/current/weather conditions provide a better fuel and safety trade-off.

Important:
This should remain secondary to route optimization.

Classification:
OUR DIFFERENTIATOR

---

# 16. CARGO DEADLINE-AWARE ROUTING

Cargo requirements can become optimization constraints.

Example:

Cargo:
Fresh Vegetables

Maximum delivery time:
72 hours

ROUTE A
ETA: 4.2 days
Deadline: FAILED

ROUTE B
ETA: 2.9 days
Safety: High
Deadline: SATISFIED

ROUTE C
ETA: 2.5 days
Safety: Low
Deadline: SATISFIED BUT RISKY

Recommended:
Route B.

Reason:
"It satisfies the cargo deadline while maintaining an acceptable safety level and reasonable fuel consumption."

Classification:
OUR DIFFERENTIATOR

---

# 17. ALGORITHM PERFORMANCE TRANSPARENCY

PSS07 asks for a reasonably fast algorithm.

The prototype should demonstrate this.

Show:

Optimization complete

Routes evaluated: 1,250
Pareto solutions: 18
Recommended route: Route B
Computation time: 2.84 seconds

Also show:

Algorithm:
Theta* + NSGA-II

Do NOT fake performance numbers. Use actual measured runtime from the prototype.

Classification:
CORE PSS07 REQUIREMENT

---

# 18. MAP / DATA MODEL

Use a navigation grid or graph.

Each navigable cell/segment can contain:

- Latitude
- Longitude
- Navigability
- Wind speed
- Wind direction
- Wave height
- Wave direction
- Current speed
- Current direction
- Weather/risk value
- Optional piracy risk
- Optional ecological constraint

The route is a sequence of geographic/grid points.

The system should avoid land/blocked cells.

---

# 19. DATA STRATEGY FOR PROTOTYPE

Do not block development waiting for perfect real-world ocean datasets.

Use a hybrid strategy:

### Static prototype data

- Indian Ocean navigation grid
- Major port coordinates
- Land/obstacle mask
- Sample environmental zones

### Environmental scenarios

Use baseline conditions plus controlled simulated changes.

Example:

BASELINE:
Wave height = 2.1 m

WEATHER CHANGE:
Wave height = 5.8 m in a route corridor

The important prototype demonstration is:

Environmental input changes
-> route evaluation changes
-> optimal route changes

Do not call simulated data "live data."

If real APIs are added later, clearly separate:

- Real forecast data
- Simulated demo scenario

---

# 20. UI / USER FLOW

Keep the prototype to approximately 4 main screens.

## Screen 1 — Landing Page

Show:

SAMUDRA-X
Dynamic Multi-Objective Ship Voyage Optimizer

Plan Smart. Sail Safe. Adapt Continuously.

Feature highlights:

- Ship-Aware Routing
- Ocean-Aware Optimization
- Multi-Objective Routing
- Dynamic Rerouting

Button:

START VOYAGE

---

## Screen 2 — Voyage Planner

Inputs:

### Voyage
- From Port
- To Port

### Ship
- Ship selection
- Ship type
- Draft
- Speed
- Displacement
- Efficiency/SFOC

### Cargo
- Cargo type
- Cargo deadline

### Departure
- Departure time/window

### Optimization priorities
- Fuel %
- Time %
- Safety %

### Environmental snapshot
- Wind
- Waves
- Current
- Weather

Button:

OPTIMIZE VOYAGE

---

## Screen 3 — Optimization Result

Large maritime map.

Show:

- Origin
- Destination
- 3–5 candidate routes
- Recommended route
- Weather/risk zones

Route cards:

Route A
- Fuel
- ETA
- Safety
- Deadline

Route B
- Fuel
- ETA
- Safety
- Deadline
- RECOMMENDED

Route C
- Fuel
- ETA
- Safety
- Deadline

Also show:

### WHY THIS ROUTE?

And:

- Algorithm
- Routes evaluated
- Computation time

Button:

START VOYAGE

---

## Screen 4 — Live Voyage Dashboard

Show:

### Map
- Port A
- Port B
- Current ship position
- Current route
- Alternative routes
- Weather/risk zones
- Destination
- Route progress

### Ship information
- Ship name
- Speed
- Fuel
- ETA
- Cargo
- Cargo deadline
- Safety score

### Environment
- Wind
- Waves
- Current
- Weather

Main demo control:

SIMULATE WEATHER CHANGE

After clicking:

1. Weather changes
2. Risk increases
3. Current route becomes risky
4. RE-OPTIMIZING appears
5. New route is calculated
6. Map changes
7. Old vs new route comparison appears
8. Explanation appears

---

# 21. USER FLOW

START
  |
LANDING
  |
START VOYAGE
  |
SELECT SHIP
  |
SELECT FROM/TO PORT
  |
ENTER CARGO/DEADLINE
  |
SET DEPARTURE
  |
SET FUEL/TIME/SAFETY PRIORITIES
  |
VIEW ENVIRONMENT
  |
OPTIMIZE VOYAGE
  |
THETA* ROUTE GENERATION
  |
CANDIDATE ROUTES
  |
SHIP + ENVIRONMENT EVALUATION
  |
NSGA-II
  |
PARETO FRONT
  |
3–5 ROUTE RESULTS
  |
EXPLAIN RECOMMENDATION
  |
START VOYAGE
  |
LIVE DASHBOARD
  |
ENVIRONMENT CHANGES
  |
RISK DETECTED
  |
RE-OPTIMIZE
  |
NEW ROUTE
  |
OLD vs NEW
  |
CONTINUE VOYAGE
  |
DESTINATION

The user should NOT need to understand Theta* or NSGA-II to use the product. These are behind-the-scenes technical components.

---

# 22. RECOMMENDED SOFTWARE ARCHITECTURE

Recommended high-level architecture:

FRONTEND
  |
  | REST/JSON
  v
BACKEND API
  |
  +------------------+
  |                  |
  v                  v
ROUTING ENGINE    DATA SERVICES
  |
  +--------------------------+
  |                          |
  v                          v
THETA*                  ENVIRONMENT
  |                     PROCESSING
  v                          |
CANDIDATE ROUTES              |
  |                          |
  +------------+-------------+
               |
               v
          ROUTE EVALUATOR
               |
       +-------+-------+
       |       |       |
       v       v       v
      FUEL    TIME    RISK
               |
               v
            NSGA-II
               |
               v
          PARETO FRONT
               |
               v
       DECISION / CONSTRAINT
            LAYER
               |
               v
       RECOMMENDED ROUTE
               |
               v
       LIVE MONITORING
               |
               v
        RE-OPTIMIZATION

Recommended initial stack:

Frontend:
- React or Next.js
- TypeScript
- Map library such as Leaflet/MapLibre depending on implementation

Backend:
- Python
- FastAPI or Flask

Algorithm:
- Python
- NumPy
- Pandas
- custom Theta*
- custom or suitable NSGA-II implementation

Visualization:
- Leaflet/MapLibre
- Plotly where useful

Data:
- JSON/CSV/GeoJSON for prototype
- SQLite/PostgreSQL only if persistence becomes necessary

Important:
Do not introduce microservices unless genuinely required.

---

# 23. API CONCEPT

Possible endpoints:

POST /api/v1/route/optimize

Request:
- origin
- destination
- ship
- cargo
- deadline
- departure_time
- objective_weights
- environment/scenario

Response:
- candidate routes
- Pareto metrics
- recommended route
- explanation
- computation time

POST /api/v1/voyage/reroute

Request:
- current route
- current position
- updated environment
- ship
- remaining constraints

Response:
- old route
- new route
- changed metrics
- explanation
- computation time

GET /api/v1/ports

GET /api/v1/ships

GET /api/v1/environment

Exact endpoint names may change during implementation.

---

# 24. DOMAIN OBJECTS

Core domain objects:

Ship
- id
- name
- type
- length
- beam
- draft
- displacement
- cruising_speed
- max_speed
- efficiency
- sfoc
- fuel_capacity

Port
- id
- name
- latitude
- longitude

Cargo
- type
- deadline
- optional priority

EnvironmentCell
- latitude
- longitude
- navigable
- wind_speed
- wind_direction
- wave_height
- wave_direction
- current_speed
- current_direction
- weather_risk
- optional piracy_risk
- optional ecological_constraint

Route
- id
- waypoints
- fuel
- time
- risk
- deadline_status
- score/selection metadata

OptimizationRequest
- origin
- destination
- ship
- cargo
- deadline
- departure
- fuel_weight
- time_weight
- safety_weight
- environment_scenario

VoyageState
- current_position
- current_route
- fuel_remaining
- eta
- current_environment
- safety_score

---

# 25. FRONTEND COMPONENT CONCEPT

Suggested component hierarchy:

App
|
+-- LandingPage
|
+-- VoyagePlanner
|   +-- PortSelector
|   +-- ShipSelector
|   +-- CargoForm
|   +-- DepartureSelector
|   +-- ObjectiveSliders
|   +-- EnvironmentSnapshot
|   +-- OptimizeButton
|
+-- OptimizationResults
|   +-- MaritimeMap
|   +-- RouteLayer
|   +-- RouteComparison
|   +-- RouteCard
|   +-- RecommendationPanel
|   +-- ParetoChart
|   +-- PerformancePanel
|
+-- LiveVoyageDashboard
    +-- MaritimeMap
    +-- ShipStatus
    +-- EnvironmentPanel
    +-- RouteProgress
    +-- WeatherSimulationControl
    +-- ReroutingPanel
    +-- OldVsNewComparison

Keep components modular, but do not over-engineer.

---

# 26. DEMO STORY — 2 TO 3 MINUTES

The demo should follow:

STEP 1
Select ship.

STEP 2
Select Mumbai -> Singapore.

STEP 3
Enter cargo/deadline.

STEP 4
Set Fuel/Time/Safety priorities.

STEP 5
Click Optimize Voyage.

STEP 6
System generates feasible routes using Theta*.

STEP 7
NSGA-II evaluates/evolves routes using fuel, time and safety.

STEP 8
Show Pareto alternatives.

STEP 9
Recommend one route and explain why.

STEP 10
Start/simulate voyage.

STEP 11
Simulate weather change.

STEP 12
Current route risk increases.

STEP 13
System re-optimizes.

STEP 14
New route appears.

STEP 15
Compare old/new fuel, ETA and safety.

STEP 16
Optionally demonstrate departure time/cargo deadline.

Closing statement:

"The optimal route is not static. Our system continuously adapts the voyage plan to the vessel, objectives and changing ocean conditions."

---

# 27. DEMO DATA

Use deterministic demo scenarios so the presentation is reliable.

Example voyage:

Mumbai Port -> Singapore Port

Example ship:

MV Bharat
Type: Container Ship
Draft: 12.5 m
Cruising speed: 18 knots
SFOC: use a clearly labeled prototype value if not based on a validated source

Example priorities:

Fuel: 35%
Time: 25%
Safety: 40%

Example cargo:

General Cargo
Deadline: 72 hours

Example weather event:

Storm/high-wave zone intersects the originally recommended route.

Important:
Do not hardcode fake "AI results" without the algorithm producing them. Demo data can be deterministic, but outputs should be generated by the actual prototype pipeline.

---

# 28. ENGINEERING PRINCIPLES FOR AI CODING AGENTS

Any coding agent working on this project must:

1. Read this AGENT.md first.
2. Preserve PSS07 alignment.
3. Avoid scope creep.
4. Prefer simple, maintainable architecture.
5. Keep algorithm code separate from API/UI code.
6. Keep domain models explicit.
7. Use typed request/response models where appropriate.
8. Validate inputs.
9. Handle invalid ports, invalid ship data and impossible routes gracefully.
10. Avoid fake data being presented as real-time data.
11. Avoid claiming scientifically validated physics unless actually validated.
12. Measure actual algorithm runtime.
13. Keep deterministic demo scenarios available.
14. Make the dynamic rerouting flow reproducible.
15. Keep configuration separate from hardcoded business logic.
16. Add comments around algorithm assumptions.
17. Write tests for route evaluation and constraints.
18. Do not introduce unnecessary dependencies.
19. Do not create unrelated features.
20. Before major architecture changes, explain why the existing design is insufficient.

---

# 29. ALGORITHM SEPARATION

Keep these modules logically separate:

routing/
  theta_star.py
  route_generator.py

optimization/
  nsga2.py
  fitness.py
  pareto.py
  weighted_selection.py

models/
  ship.py
  port.py
  cargo.py
  environment.py
  route.py
  voyage.py

environment/
  grid.py
  weather.py
  currents.py
  waves.py
  risk.py

services/
  route_service.py
  reroute_service.py
  departure_service.py
  recommendation_service.py

api/
  routes.py
  ships.py
  ports.py
  environment.py

frontend/
  planner/
  results/
  dashboard/
  map/

The exact folder structure can change, but the separation of concerns should remain.

---

# 30. TESTING REQUIREMENTS

At minimum test:

### Routing
- Route does not cross blocked/land cells.
- Valid origin/destination produces route.
- Invalid origin/destination is handled.

### Ship model
- Ship parameters are validated.
- Different ship parameters can influence route evaluation.

### Environment
- Wind affects evaluation.
- Waves affect evaluation.
- Current affects effective speed/evaluation.
- Risk zones affect safety.

### Optimization
- NSGA-II returns valid candidate routes.
- Pareto filtering works.
- Multiple non-dominated routes can be returned.

### Constraints
- Cargo deadline failure is detected.
- Deadline-satisfying route can be preferred when appropriate.

### Rerouting
- Environmental change increases risk.
- Re-optimization can generate a different route.
- Old/new metrics are computed.

### Performance
- Actual optimization runtime is measured.

---

# 31. NON-FUNCTIONAL REQUIREMENTS

Prototype should be:

- Fast enough for a live demo
- Responsive
- Visually clear
- Explainable
- Reproducible
- Modular
- Easy to deploy locally
- Easy to demonstrate without internet if possible
- Robust against invalid inputs

The algorithm should return results within a reasonable computational time for the prototype scenario.

Do not optimize prematurely. Measure first.

---

# 32. SECURITY / RELIABILITY BASICS

Even though this is a prototype:

- Validate API inputs.
- Do not execute arbitrary uploaded code/data.
- Do not expose secrets in frontend code.
- Use environment variables for API keys.
- Do not trust client-provided route metrics.
- Recalculate important metrics server-side.
- Handle missing environmental data gracefully.

---

# 33. WHAT COUNTS AS SUCCESS

A successful prototype allows a judge to see:

1. A ship is selected.
2. Ports are selected.
3. Ship characteristics matter.
4. Weather/ocean conditions matter.
5. Fuel/time/safety are optimized together.
6. Multiple routes are generated.
7. The system explains the recommendation.
8. The route is not simply the shortest path.
9. Environmental changes can make the optimal route change.
10. The system can re-optimize.
11. The algorithm is reasonably fast.
12. The concept is useful for Indian Ocean shipping.

If these 12 points work, the prototype is strong enough for the intended Round 1 demonstration.

---

# 34. FEATURES TO AVOID UNTIL CORE IS COMPLETE

Do NOT implement these before the main flow works:

- User authentication
- Role-based access control
- Admin dashboard
- Full database management
- Fleet management
- Port ERP
- Container tracking
- Crew management
- Billing
- Notifications
- Chatbot
- Blockchain
- IoT hardware
- Full AIS
- Satellite infrastructure
- Complex cloud architecture
- Microservices
- Kubernetes
- Digital twin of the entire port
- Generic "AI assistant"

These can distract from the actual PSS07 problem.

---

# 35. DIFFERENTIATION STRATEGY

The project should be positioned around:

## Ship-aware
Different vessels can produce different optimal routes.

## Ocean-aware
Wind, waves, currents and risk affect route evaluation.

## Multi-objective
Fuel, time and safety are optimized together.

## Explainable
The system explains why a route was selected.

## Adaptive
The route can change when conditions change.

## Constraint-aware
Cargo deadlines can influence route selection.

## Time-aware
Departure time can influence expected voyage conditions.

## Performance-aware
Actual computation time is shown.

---

# 36. IMPORTANT PRODUCT LANGUAGE

Prefer:

"multi-objective optimization"

"ship-aware routing"

"ocean-aware routing"

"dynamic rerouting"

"Pareto-optimal alternatives"

"environment-aware route evaluation"

"constraint-aware voyage planning"

"explainable recommendation"

"adaptive voyage optimization"

Avoid unsupported buzzwords such as:

"revolutionary AI"

"100% accurate"

"real-time" unless real-time data is actually used

"predicts the ocean perfectly"

"fully autonomous navigation"

"guaranteed safest route"

---

# 37. IF AN AI AGENT SUGGESTS A NEW FEATURE

Before implementing it, answer:

1. Which PSS07 requirement does it support?
2. Is it required for the demo?
3. Does it improve technical depth?
4. Does it improve differentiation?
5. Can it be implemented reliably within prototype scope?
6. Does it create additional screens/backend complexity?
7. What existing feature would be delayed by implementing it?

Then classify it:

CORE PSS07 REQUIREMENT
or
INSPIRED BY PREVIOUS SOLUTIONS
or
OUR DIFFERENTIATOR
or
OPTIONAL/FUTURE FEATURE

If it does not materially improve the project, reject it.

---

# 38. DEVELOPMENT ORDER

Build in this order:

PHASE 1
Project skeleton + domain models

PHASE 2
Indian Ocean navigation grid + ports

PHASE 3
Theta* baseline routing

PHASE 4
Ship-aware route evaluation

PHASE 5
Fuel/time/risk objective functions

PHASE 6
NSGA-II optimization

PHASE 7
Pareto route visualization

PHASE 8
Voyage planner UI

PHASE 9
Explainable recommendation

PHASE 10
Live voyage dashboard

PHASE 11
Dynamic weather-change simulation

PHASE 12
Dynamic rerouting

PHASE 13
Cargo deadline constraint

PHASE 14
Departure-time optimization

PHASE 15
Performance measurement + testing

PHASE 16
UI polish + demo reliability

Do NOT build phases 13–16 before phases 1–12 are stable.

---

# 39. FINAL ARCHITECTURE SUMMARY

The final prototype is:

                USER
                  |
                  v
          VOYAGE PLANNER
                  |
                  v
        SHIP + PORT + CARGO
                  |
                  v
       ENVIRONMENTAL CONDITIONS
                  |
                  v
        THETA* PATH GENERATION
                  |
                  v
          CANDIDATE ROUTES
                  |
                  v
       SHIP-AWARE EVALUATION
                  |
        +---------+---------+
        |         |         |
       FUEL      TIME      RISK
        |         |         |
        +---------+---------+
                  |
                  v
               NSGA-II
                  |
                  v
            PARETO FRONT
                  |
                  v
        DEADLINE + PREFERENCES
                  |
                  v
        EXPLAINABLE DECISION
                  |
                  v
          RECOMMENDED ROUTE
                  |
                  v
           LIVE VOYAGE
                  |
                  v
         WEATHER CHANGES
                  |
                  v
           RISK INCREASE
                  |
                  v
            RE-OPTIMIZE
                  |
                  v
            NEW ROUTE
                  |
                  v
          OLD vs NEW RESULT

This architecture is the core identity of SAMUDRA-X.

---

# 40. MASTER INSTRUCTION FOR FUTURE AI AGENTS

You are an engineering/design agent working on SAMUDRA-X, a focused SIH PSS07 prototype.

Your primary goal is to help build a technically credible, realistically implementable, visually strong prototype for dynamic multi-objective ship voyage optimization in the Indian Ocean.

Always preserve the following core:

SHIP-AWARE
+
OCEAN-AWARE
+
MULTI-OBJECTIVE
+
PARETO-BASED
+
EXPLAINABLE
+
DYNAMICALLY ADAPTIVE

Use Theta* for feasible baseline route generation and NSGA-II for multi-objective optimization where appropriate.

The primary objectives are:

FUEL
TIME
SAFETY/RISK

The system must be capable of demonstrating:

PORT A -> PORT B
        |
SHIP CHARACTERISTICS
        |
ENVIRONMENT
        |
MULTIPLE ROUTES
        |
OPTIMIZATION
        |
RECOMMENDED ROUTE
        |
WEATHER CHANGE
        |
DYNAMIC REROUTING

Do not turn the system into a maritime ERP.

Do not add features simply because they sound impressive.

Optimize for:
- PSS07 alignment
- technical credibility
- practical feasibility
- clear UX
- strong SIH demonstration
- differentiation
- maintainability

When there is a conflict between adding a flashy feature and improving the core routing intelligence, improve the routing intelligence.

When making architecture decisions, prefer the simplest design that can convincingly demonstrate the PSS07 solution.

END OF AGENT CONTEXT


# 41. MAP TECHNOLOGY — MAPBOX

## Prototype Map Requirement

For the prototype, use **Mapbox** as the primary interactive mapping platform.

Preferred stack:

- Mapbox Maps SDK / Mapbox GL JS for the web map
- Mapbox access token stored securely as an environment variable
- GeoJSON for route overlays and environmental zones
- Mapbox layers/sources for routes, ship position, risk zones and weather visualization

Do NOT replace Mapbox with Leaflet/MapLibre for the primary prototype map unless the project owner explicitly requests it.

## Map Responsibilities

The Mapbox-based interface should support:

1. Indian Ocean map view
2. Origin port marker
3. Destination port marker
4. Ship/current-position marker
5. Route A/B/C candidate paths
6. Recommended route highlighting
7. Land/blocked-area visualization where needed
8. Weather/risk zones
9. Wind/wave/current overlays where practical
10. Old-vs-new route visualization during rerouting
11. Animated or clearly updated ship position for the demo
12. Interactive zoom/pan
13. Route click/selection
14. Route metric display through popups/tooltips/panels

## Map Data Flow

The algorithm should NOT depend on Mapbox for optimization.

Correct separation:

Routing/Optimization Engine
        |
        v
Route geometry / GeoJSON
        |
        v
Backend API
        |
        v
Frontend
        |
        v
Mapbox

Mapbox is the VISUALIZATION and INTERACTION layer.

Theta*, NSGA-II, route evaluation and environmental calculations must remain independent of the Mapbox rendering code.

## Route Representation

Represent routes as GeoJSON LineString features wherever practical.

Example conceptual structure:

Feature
- type: Feature
- geometry:
  - type: LineString
  - coordinates: [[lon, lat], ...]
- properties:
  - route_id
  - fuel
  - eta
  - safety
  - deadline_status
  - recommended
  - route_status

This allows the same route result to be consumed by the frontend and rendered as Mapbox layers.

## Recommended Map Layer Structure

Mapbox layers can conceptually include:

1. base-map
2. land / navigation constraints
3. environmental-risk-zones
4. weather-zones
5. candidate-route-a
6. candidate-route-b
7. candidate-route-c
8. recommended-route
9. ship-position
10. destination
11. rerouting-old-route
12. rerouting-new-route

Keep route styling logically separated so the user can immediately distinguish:

- Candidate routes
- Recommended route
- Current route
- Old route
- New route

Do not hardcode styling logic throughout React components. Keep map-layer configuration centralized.

## Dynamic Rerouting Visualization

During the WOW demo:

INITIAL:
Mapbox displays the recommended route.

After:
SIMULATE WEATHER CHANGE

Then:

1. Environmental scenario changes.
2. Backend re-evaluates the current route.
3. Current route becomes high-risk.
4. Backend re-optimizes.
5. New route GeoJSON is returned.
6. Frontend updates Mapbox sources/layers.
7. Old route remains temporarily visible for comparison.
8. New route is highlighted.
9. A side panel displays old-vs-new fuel, ETA and safety.

The visual transition should make the following obvious:

WEATHER CHANGE
    ->
CURRENT ROUTE RISKY
    ->
RE-OPTIMIZATION
    ->
NEW ROUTE

## Mapbox Security

Never hardcode a secret Mapbox token in source code.

Use an environment variable, for example:

VITE_MAPBOX_TOKEN=...

or the environment convention appropriate for the selected frontend framework.

Only expose a browser-safe public Mapbox token where required by Mapbox. Do not commit secrets to Git.

Provide a `.env.example` file, for example:

VITE_MAPBOX_TOKEN=YOUR_MAPBOX_PUBLIC_TOKEN

Do not commit the actual `.env` file.

## Prototype Offline/Fallback Consideration

The algorithm should still be runnable independently of Mapbox.

If Mapbox is unavailable because of:

- missing token
- network failure
- API issue

the routing engine should still be testable and return route GeoJSON/results.

The UI may show a clear map-unavailable state rather than crashing the entire application.

## Mapbox Implementation Principle

Do not put routing intelligence inside the map component.

Bad:

Map component calculates fuel, NSGA-II, route optimization.

Good:

Backend/algorithm:
Theta* -> NSGA-II -> route metrics -> GeoJSON

Frontend:
API result -> Mapbox visualization

This separation is mandatory for maintainability and future replacement of the mapping provider if needed.

## Mapbox Prototype Goal

The map should visually communicate the core product story:

SHIP
  |
  v
CURRENT ROUTE
  |
WEATHER / OCEAN CONDITIONS
  |
RISK CHANGE
  |
RE-OPTIMIZATION
  |
NEW OPTIMAL ROUTE

The map is therefore a core demonstration component, not merely a background map.

