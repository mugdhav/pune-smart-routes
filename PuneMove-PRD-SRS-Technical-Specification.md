# PuneMove — Product Requirements & Technical Handoff Specification

**Document type:** Product Requirements Document (PRD) + Software Requirements Specification (SRS) + Technical Design  
**Product:** PuneMove  
**Version:** 1.0  
**Prepared:** 4 December 2026  
**Delivery target:** Responsive web application / Progressive Web App (PWA)  
**Initial geography:** Pune urban area and connected commuter corridors  
**Primary optimization:** Lowest feasible monetary cost  
**Secondary optimization:** Minimum waiting time  
**Supported modes:** Pune Metro Lines 1, 2 and 3 (Pink Line), PMPML bus, auto-rickshaw, walking  
**Destination handling:** Single destination; multiple destinations in fixed or optimized order

---

## 0. Handoff note and source-of-truth rules

This package is intended to be handed to a capable software-building model or engineering team. It is a build specification, not evidence that transport data integrations or live feeds are already available.

**Important data-validation rule:** Transport facts, timetables, fares, station openings and feed availability change. Do not hard-code any schedule, fare, station count, station status, route geometry or live-data capability based only on this document or an earlier conversational summary. Before launch, verify every operational fact against the relevant operator or regulator and record the source URL, retrieval time, effective date, validity period and confidence.

In particular:
- The Pink Line (Maan/Hinjawadi–District Court) must be represented as a separate line/operator data adapter where applicable. Its station master and operational status must be loaded from current authoritative information.
- District Court is a key interchange in the Metro network; validate the actual pedestrian path, access points, platform transfer and transfer time from authoritative station information and mapped pedestrian access.
- The PMPML GTFS feed previously identified is community-maintained. Treat it as provisional until validated against PMPML. GTFS schedule data is not live vehicle tracking.
- Auto-rickshaw tariffs must be sourced from current official tariff notifications/cards. The simplified tariff formula is only a fare-engine rule candidate and must support rounding, effective dates, surcharge rules and meter caveats.
- Do not claim real-time Metro arrival predictions, PMPML vehicle positions, ticketing or auto availability unless an authorized working integration exists.

### Source register to verify during discovery
| Domain | Starting reference | Validation required |
|---|---|---|
| Purple/Aqua Metro | https://www.punemetrorail.org/ | Current routes, station master, timetable, fares, alerts, data reuse terms |
| Pink Line | https://punerimetro.in/ | Current operational stations, timetable, fares, operator feed and reuse terms |
| Pink Line timetable | https://punerimetro.in/passenger-info/time-table | Service calendar, departure times, direction, exceptions |
| Pink Line fare table | https://punerimetro.in/passenger-info/fare-table | Fare matrix and validity |
| PMRDA | https://www.pmrda.gov.in/ | Project and commissioning status |
| PMPML GTFS discovery | https://mobilitydatabase.org/feeds/gtfs/mdb-3137 | Publisher, freshness, completeness, licensing and validation |
| PMPML GTFS project | https://github.com/croyla/pmpml-gtfs/ | Provenance and refresh process |
| PMPML app | https://play.google.com/store/apps/details?id=in.chartr.pmpml | Whether any documented/authorized real-time API exists |
| Maharashtra transport | https://transport.maharashtra.gov.in/ | Current rickshaw tariff notifications and rules |
| OpenStreetMap | https://www.openstreetmap.org/ | OSM attribution and ODbL compliance |
| GTFS specification | https://gtfs.org/documentation/schedule/reference/ | Feed parsing rules |
| OpenTripPlanner | https://opentripplanner.org/ | Candidate transit routing engine |
| Valhalla | https://valhalla.github.io/valhalla/ | Pedestrian and road routing |

---

# 1. Executive summary

PuneMove is a web-first multimodal journey planner that helps people travel across Pune using a cost-first combination of Metro, PMPML buses, auto-rickshaws and walking.

The user enters one origin and one or more destinations. They may retain the entered destination order or ask the system to optimize the order. PuneMove generates feasible journey alternatives and ranks them by total monetary cost. Waiting time is the secondary optimization criterion; total journey duration, walking distance and transfer count are additional comparison attributes and configurable constraints.

PuneMove must show transparent segment-level instructions and costs, the expected departure/arrival times, waiting and transfer durations, walking distances, source freshness and confidence. It must distinguish scheduled information from live observations and estimates.

## 1.1 Product decisions (confirmed)
| Decision | Selected direction |
|---|---|
| Platform | Web first; responsive desktop, tablet and mobile |
| Delivery style | PWA-ready; no native app required for MVP |
| Destinations | Both fixed order and automatically optimized order |
| Primary objective | Lowest feasible total cost |
| Secondary objective | Minimum waiting time |
| Transport modes | Metro (Purple, Aqua, Pink), PMPML, auto-rickshaw, walking |
| Initial geography | Pune |
| Ticketing/booking | Out of MVP scope |
| Account requirement | Not required for basic planning |

## 1.2 Product goals
1. Find the lowest-cost feasible multimodal journey.
2. Reduce waiting at scheduled transit connections.
3. Make transfers and last-mile access understandable.
4. Support one or many destinations.
5. Make fares and estimates transparent.
6. Avoid suggesting impossible connections or closed stations.
7. Provide a reliable foundation for later live-data and ticketing integrations.

## 1.3 Non-goals for MVP
- Selling or validating tickets.
- Booking or dispatching auto-rickshaws.
- Guaranteeing vehicle availability.
- Operating a payment wallet.
- Replacing official operator apps.
- Guaranteeing real-time arrival predictions without authorized live data.
- Nationwide coverage.

---

# 2. Users, personas and primary scenarios

## 2.1 Personas
| Persona | Need | Product value |
|---|---|---|
| Daily commuter | Predictable, low-cost commute | Cost-first recurring route |
| Student | Minimize daily travel expense | Bus/Metro/walking combinations |
| IT corridor commuter | Connect Hinjawadi with central Pune | Pink Line plus interchange/feeder options |
| Visitor | Understand unfamiliar routes | Landmark search and step-by-step guidance |
| Multi-stop traveller | Visit several places efficiently | Fixed or optimized stop sequence |

## 2.2 Primary user journey
1. User opens PuneMove.
2. User enters source by text, map pin or optional browser geolocation.
3. User adds one or more destinations.
4. User chooses **Fixed order** or **Optimize order**.
5. User sets departure time or arrival-by time and optional constraints.
6. User enables/disables modes and sets maximum walking distance, maximum transfers and optional budget.
7. The system validates locations and service-data coverage.
8. The routing engine builds feasible multimodal alternatives.
9. The result list is ranked by total fare, then waiting time.
10. User compares alternatives and opens a route.
11. User sees map, chronological legs, fare breakdown, transfer instructions, and data freshness.
12. User can save/share the route (optional account or local browser storage), start a non-guaranteed navigation view, or recalculate.
13. User may submit feedback about fare, stop, route or actual journey.

## 2.3 Stick-figure journey storyboard
The supplied visual board contains a conceptual flow and desktop UI concepts. The logical storyboard is:

```text
 [ O ]       [ O ]       [ O ]       [ O ]
 /|\         /|\         /|\         /|\
 / \         / \         / \         / \
User        Enter       Compare     Follow
opens       source +    routes      selected
app         stops                   route
              |           |           |
              v           v           v
         [Phone UI]   [Route cards] [Map + timeline]
```

---

# 3. Functional requirements

Priority definitions: **P0** = required for MVP; **P1** = important follow-up; **P2** = later enhancement.

## 3.1 Location and journey input
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---:|---|
| FR-001 | Search for origin and destinations by place, address, landmark, Metro station or bus stop | P0 | Suggestions are selectable and resolve to a canonical location and coordinates |
| FR-002 | Allow map-pin selection | P0 | Selected point is reverse-geocoded or represented by coordinates |
| FR-003 | Allow optional browser geolocation | P0 | Permission is requested only after user action; manual entry remains available |
| FR-004 | Support one origin and at least one destination | P0 | Invalid or missing fields are explained inline |
| FR-005 | Add, remove and reorder destinations | P0 | Updated sequence is reflected in the request |
| FR-006 | Offer fixed-order and optimized-order modes | P0 | Fixed mode preserves order; optimized mode returns a best feasible visit sequence |
| FR-007 | Support departure-at and arrival-by planning | P0 | Schedule calculations use the correct temporal direction |
| FR-008 | Support mode selection | P0 | User can enable/disable Metro, bus, auto and walking |
| FR-009 | Support constraints | P1 | Maximum walking, transfers, budget and accessibility preferences are applied or disclosed if unsupported |

## 3.2 Transport network
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---:|---|
| FR-010 | Represent Purple Line | P0 | Current verified stations, edges, trips/fares and status are loaded |
| FR-011 | Represent Aqua Line | P0 | Current verified stations, edges, trips/fares and status are loaded |
| FR-012 | Represent Pink Line | P0 | Current verified station master, commissioned/open status, timetable and fares are loaded |
| FR-013 | Represent District Court interchange | P0 | Inter-line transfer is possible only through valid mapped transfer paths |
| FR-014 | Import PMPML routes/stops/trips | P0 | Validated GTFS schedule is searchable |
| FR-015 | Represent walking access/egress and transfers | P0 | Pedestrian graph supplies distance and duration |
| FR-016 | Estimate auto-rickshaw legs | P0 | Road distance and effective tariff produce a labelled estimate |
| FR-017 | Track service alerts and station closures | P1 | Closed or disrupted services are excluded or clearly flagged |
| FR-018 | Display live bus/Metro data where authorized | P2 | Live data is clearly distinguished from timetable estimates |

## 3.3 Routing, ranking and results
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---:|---|
| FR-019 | Generate feasible multimodal routes | P0 | Routes respect service times, transfer feasibility and mode constraints |
| FR-020 | Rank by lowest total monetary cost | P0 | Cheapest feasible route is first |
| FR-021 | Use waiting time as secondary rank criterion | P0 | For equal/near-equal costs, lower waiting ranks higher according to documented tie policy |
| FR-022 | Show total journey time | P0 | Includes access, waiting, in-vehicle, transfer and egress time without double counting |
| FR-023 | Show segment-wise cost | P0 | Every paid leg has a fare or an explicit unavailable/estimated state |
| FR-024 | Show walking distance/time | P0 | Each walking leg is visible |
| FR-025 | Show transfers and connection buffers | P0 | Transfer time is represented explicitly |
| FR-026 | Return alternative routes | P0 | Return up to configured K non-dominated feasible alternatives |
| FR-027 | Show source freshness/confidence | P0 | Each leg indicates scheduled/live/estimated and last updated time |
| FR-028 | Explain no-route outcomes | P0 | Show reason where possible: no service, closed station, constraint, missing data |
| FR-029 | Recalculate route | P1 | Replanning accepts new time/location/alert context |
| FR-030 | Save/share journey | P1 | Shared route contains no sensitive location history unless user explicitly shares it |

## 3.4 Multi-destination planning
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---:|---|
| FR-031 | Fixed-order multi-stop planning | P0 | Optimizes each leg while respecting entered sequence and time continuity |
| FR-032 | Optimized stop order | P0 | Finds least-cost feasible sequence within configured stop limit |
| FR-033 | Respect opening/appointment time windows when supplied | P2 | Sequence cannot violate hard time windows |
| FR-034 | Limit MVP optimized stops | P0 | Maximum 8 destinations, configurable |
| FR-035 | Show proposed stop order and rationale | P0 | User can see and switch to fixed order |

## 3.5 Journey execution and feedback
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---:|---|
| FR-036 | Show chronological route timeline | P0 | User can follow each leg and transfer |
| FR-037 | Show route on interactive map | P0 | Map highlights mode-specific paths and transfer nodes |
| FR-038 | Show service-data caveats | P0 | Timetable vs live vs estimate is unambiguous |
| FR-039 | Collect route/fare feedback | P1 | Feedback is associated with a route/data version, not unnecessary user identity |
| FR-040 | Provide accessible instructions | P1 | Keyboard and screen-reader users can navigate the journey |

---

# 4. Business rules and optimization policy

## 4.1 Cost-first ranking
The default ranking is lexicographic:
1. Reject infeasible journeys.
2. Minimize total monetary cost.
3. For routes within a configurable cost-equivalence band, minimize expected waiting time.
4. Then minimize total elapsed journey time.
5. Then minimize transfer count and excessive walking.

The equivalence band must be configurable and disclosed. Do not silently treat materially different fares as equal.

A user may choose a budget ceiling or mode constraints. If no route satisfies them, explain which constraint prevents a result.

## 4.2 Time model
`total_elapsed_time = arrival_time - departure_time`

For reporting, decompose elapsed time into:
- walking/access time,
- scheduled waiting time,
- in-vehicle travel time,
- transfer/interchange walking and buffer,
- egress walking time.

Avoid double-counting transfer walking as both walking and transfer time. Define a single accounting convention in code and tests.

## 4.3 Fare model
`total_cost = sum(segment_fares)`

Fare engine must be data-driven and versioned:
- Operator/mode.
- Fare product or tariff type.
- Distance band or origin-destination pair.
- Base fare and incremental rule.
- Rounding rule.
- Surcharge and eligibility rules.
- Effective start/end date.
- Source URL and verification timestamp.
- Confidence and manual review status.

Auto fare must be labelled **estimated meter fare**, not guaranteed price. Apply only verified current rules and explain any meter rounding or tariff transition caveat.

## 4.4 Feasibility
A journey is feasible only if:
- Boarding station/stop is operational for the requested date/time.
- The service runs on that date.
- The passenger can reach the boarding point before departure with a configurable safety buffer.
- Transfer time is physically possible.
- The destination can be reached within the supported network.
- User constraints are respected.

## 4.5 Multi-stop optimization
Fixed order: preserve the user sequence and optimize each leg using the prior leg's arrival time.

Optimized order: solve a time-dependent, directed, multi-stop routing problem. Pairwise route costs depend on departure time and service schedules; do not assume a static symmetric distance matrix. For up to 8 destinations, use exact dynamic programming/branch-and-bound where practical, with a time budget and deterministic heuristic fallback. Always disclose if a heuristic/approximate solution is returned.

---

# 5. User interface specification

## 5.1 Information architecture
Primary navigation:
- Plan Journey
- Explore Map
- Saved Journeys (P1)
- Recent Trips (P1)
- Help / About data

Main screens:
1. Home / journey input.
2. Destination manager.
3. Preferences.
4. Route results.
5. Route detail and map.
6. Journey guidance.
7. Feedback.
8. Data/admin health dashboard (internal).

## 5.2 Home screen
Required elements:
- PuneMove brand and primary navigation.
- Origin search field.
- Destination list with add/remove/reorder controls.
- Fixed vs optimized order toggle.
- Date/time and depart/arrive-by control.
- Mode chips for Metro, PMPML, auto, walking.
- Cost-first label and advanced preferences.
- Find routes CTA.
- Clear validation and geolocation permission behavior.

## 5.3 Results screen
Required elements:
- Origin/destination summary.
- Map preview.
- Sort/rank indicator: Cheapest, Fastest, Balanced (fastest/balanced are comparison views, not the default ranking).
- Route cards with total fare, duration, waiting, walking, transfers and modes.
- Data freshness badges.
- Expand/collapse details.
- No-results explanation and edit constraints action.

## 5.4 Route detail screen
Required elements:
- Full route map with mode-specific styling.
- Chronological leg timeline.
- Each leg: mode, operator/line/route, origin, destination, departure, arrival, duration, fare, data type and freshness.
- Transfer walking route and minimum transfer buffer.
- Total fare breakdown.
- Warnings for estimated auto fare or stale schedule.

## 5.5 Responsive behavior
- Desktop: input/results panel and map side-by-side.
- Tablet: collapsible map and results.
- Mobile browser: stacked cards, bottom-sheet map and sticky primary action.
- Avoid relying on hover; all actions must work with touch and keyboard.

## 5.6 UI visual assets
See `assets/`:
- `punemove-product-specification-poster.png` — overall product/architecture/UI concept board.
- `ui-home-multi-destination.png` — home and multi-destination entry concept.
- `ui-route-options.png` — cost-ranked route result concept.
- `ui-route-details.png` — journey timeline and map concept.

These are visual references, not pixel-perfect production assets. Recreate them as responsive, accessible components. Validate all displayed fares, station names and example routes against real data; placeholder values in the mockups are not factual.

---

# 6. Technical architecture

## 6.1 Recommended MVP architecture
Use a modular monolith with well-separated packages. Do not introduce microservices or Kubernetes prematurely.

- Frontend: React + TypeScript + Vite (or Next.js if SSR/SEO is required).
- Mapping: MapLibre GL JS.
- Backend: Python + FastAPI.
- Transit routing: evaluate OpenTripPlanner 2 (OTP2) for GTFS/street routing; alternatively implement RAPTOR-based routing if OTP2 cannot meet custom requirements.
- Road/pedestrian routing: Valhalla or equivalent, configured for pedestrian and auto profiles.
- Database: PostgreSQL + PostGIS.
- Cache: Redis.
- Ingestion: Python scheduled jobs; validate GTFS before publication.
- Deployment: Docker; managed database; CI/CD via GitHub Actions.
- Observability: structured logs, metrics, traces, error monitoring.

## 6.2 High-level component flow
```mermaid
flowchart TD
  Browser["Responsive Web / PWA"] --> API["FastAPI API"]
  API --> Location["Location & Geocoding"]
  API --> Planner["Journey Planning Orchestrator"]
  Planner --> Transit["Transit Router (OTP2/RAPTOR)"]
  Planner --> Road["Road/Pedestrian Router"]
  Planner --> Fare["Fare Engine"]
  Planner --> Optimizer["Cost & Multi-stop Optimizer"]
  Transit --> DB["PostgreSQL + PostGIS"]
  Road --> OSM["OSM-derived routing graph"]
  Fare --> DB
  Optimizer --> Cache["Redis"]
  Ingest["Scheduled Data Ingestion"] --> DB
  Ingest --> QA["GTFS / Data Quality Validation"]
```

## 6.3 Architecture boundaries
**Frontend** must not calculate authoritative fares or route feasibility. It renders backend results.

**Location service** resolves text/place queries to canonical geographic entities. Use a provider abstraction so geocoder can be replaced.

**Transport adapters** normalize operator-specific feeds into a canonical schema.

**Routing engine** returns feasible path candidates, not just a single path.

**Fare engine** applies dated, sourced tariff rules.

**Optimizer** ranks candidates and solves multi-stop order.

**Data quality service** tracks source provenance, import versions, feed validity and missing data.

---

# 7. Data model

Use Postgres/PostGIS. Separate stable network entities from time-dependent schedules and effective-dated rules.

## 7.1 Core entities
| Table | Key fields |
|---|---|
| `location` | id, name, category, geom, source, source_ref |
| `transport_operator` | id, name, mode |
| `transport_line` | id, operator_id, line_code, line_name, color |
| `stop` | id, operator_id, name, geom, stop_type |
| `stop_alias` | stop_id, alias, language |
| `station_status` | stop_id, status, valid_from, valid_to, source_id |
| `route` | id, operator_id, short_name, long_name, mode |
| `trip` | id, route_id, service_id, direction_id |
| `stop_time` | trip_id, stop_id, sequence, arrival_sec, departure_sec |
| `service_calendar` | service_id, weekdays, start_date, end_date |
| `service_exception` | service_id, date, exception_type |
| `network_edge` | from_node, to_node, mode, geom, distance_m, duration_model |
| `transfer_link` | from_stop, to_stop, walk_distance_m, min_transfer_sec |
| `fare_rule` | operator_id, mode, rule_json, effective_from, effective_to |
| `fare_source` | id, source_url, retrieved_at, verified_at, notes |
| `service_alert` | id, entity_id, alert_type, start_at, end_at, description |
| `feed_version` | id, operator_id, feed_url, imported_at, valid_from, valid_to, checksum, status |
| `journey_request` | id, created_at, source_location, request_json |
| `journey_result` | id, request_id, rank, cost, elapsed_sec, waiting_sec, result_json |

For anonymous planning, avoid persisting exact user locations unless needed for a short-lived request. If saved journeys are added, make retention and deletion explicit.

## 7.2 Canonical node types
- Place/POI.
- Metro station entrance.
- Metro platform/boarding node.
- Bus stop/platform.
- Road intersection.
- Pedestrian junction.
- Auto pickup/drop-off access point.

Do not model an entire Metro station as one point if platform/entrance transfer distance affects feasibility.

## 7.3 Data provenance
Every imported or manually configured data record must be traceable to:
- Source organization.
- Source URL or feed identifier.
- Retrieval timestamp.
- Effective/valid date range.
- Import version/checksum.
- Validation status.
- Confidence level.
- Manual reviewer (where applicable).

---

# 8. Data ingestion and integrations

## 8.1 Metro adapters
Separate adapters for Purple, Aqua and Pink lines if their operators/data sources differ. Normalize:
- Station master and coordinates.
- Line topology and direction.
- Timetable/service calendars.
- Fare matrix/rules.
- Station operational status.
- Planned closures and service alerts.
- Accessibility/entrance details where available.

Station status enum should include at least: `planned`, `commissioned_not_open`, `operational`, `temporarily_closed`, `retired`, `unknown`.

Only `operational` stations should be offered as boarding/alighting options for a given date/time, subject to service alerts.

## 8.2 PMPML GTFS
Expected files include:
- `agency.txt`
- `routes.txt`
- `stops.txt`
- `trips.txt`
- `stop_times.txt`
- `calendar.txt`
- `calendar_dates.txt`
- `shapes.txt`
- `transfers.txt` (if provided)

Pipeline:
1. Fetch feed from configured source.
2. Verify content type, checksum and file limits.
3. Run GTFS validator.
4. Validate date coverage and service calendars.
5. Compare route/stop/trip counts to prior version.
6. Load staging tables.
7. Run referential-integrity and geographic checks.
8. Publish atomically only if quality thresholds pass.
9. Keep prior valid version for rollback.
10. Record import report and source provenance.

A community feed is not an official feed unless verified. Do not infer live bus location from scheduled GTFS. GTFS-Realtime may be added only when an authorized and operational feed is available.

## 8.3 Auto fare engine
Use configurable, effective-dated tariff rules. Do not embed a fare constant in route code. The engine must handle:
- Meter/base fare.
- Distance bands or incremental fare.
- Rounding.
- Night surcharge/time window.
- Additional authorized charges.
- Tariff validity dates.
- Estimated vs confirmed fare labels.

## 8.4 Geographic data
Use OSM-derived pedestrian and road network. Respect attribution and ODbL obligations. Validate footpath connectivity, crossings, restricted access, station entrances and transfer paths. A road route is not automatically a valid pedestrian route.

## 8.5 Data freshness policy
- Timetables: refresh on operator publication or configured schedule; validate service date before use.
- Fares: refresh on official notification; manual review before activation.
- Station status: refresh on operator/authority updates; support emergency overrides.
- OSM: scheduled refresh with version tracking.
- Live feeds: poll according to provider terms and documented update interval.

If a feed expires or fails validation, use the last known valid version only if its service-date coverage is still valid; otherwise show a data warning or suppress the affected route.

---

# 9. Routing and optimization design

## 9.1 Recommended algorithm strategy
Use a hybrid:
- Scheduled public transport: RAPTOR or OTP2 transit routing.
- Walking/auto: A* or Dijkstra on mode-specific networks.
- Multimodal alternatives: multi-label search / Pareto candidate generation.
- Multi-stop order: time-dependent dynamic programming or branch-and-bound for up to 8 destinations, with deterministic heuristic fallback.

Perform a proof of concept comparing OTP2 customization against a direct RAPTOR implementation before choosing the production transit engine.

## 9.2 Edge representation
```json
{
  "from_node": "node_a",
  "to_node": "node_b",
  "mode": "metro",
  "operator": "pink_line_operator",
  "line_id": "pink",
  "distance_m": 1200,
  "scheduled_departure": "2026-12-04T09:15:00+05:30",
  "scheduled_arrival": "2026-12-04T09:19:00+05:30",
  "fare": 10,
  "data_kind": "scheduled",
  "source_version": "feed-or-timetable-version"
}
```
Illustrative schema only.

## 9.3 Cost-first objective
Default lexicographic ranking:
1. Feasible before infeasible.
2. Lowest total fare.
3. Lowest waiting time among routes in a configurable cost-equivalence band.
4. Lowest total elapsed time.
5. Fewer transfers.
6. Lower walking distance, subject to user constraints.

Return a Pareto set so users can compare meaningful trade-offs. A fastest route is not necessarily cheapest.

## 9.4 Route candidate response
Each candidate includes:
- `total_cost`
- `currency` (INR)
- `departure_time`
- `arrival_time`
- `elapsed_seconds`
- `waiting_seconds`
- `walking_seconds`
- `walking_distance_m`
- `transfer_count`
- `legs[]`
- `ranking_reason`
- `data_freshness[]`
- `confidence`
- `warnings[]`

Each leg includes mode, operator, line/route, start/end nodes, scheduled times, estimated duration, fare, distance, data kind and source version.

## 9.5 Multi-destination behavior
Fixed order:
- Preserve sequence.
- Calculate each next leg using actual predicted arrival time.
- Carry fare/time continuously across legs.

Optimized order:
- Treat destination order as a time-dependent directed optimization problem.
- Apply destination time windows if supplied.
- Respect service calendars and transfer feasibility.
- Use exact search for configured small N where feasible.
- Enforce computation budget.
- If approximate, mark the result as approximate and expose the chosen order.
- Never present an infeasible or unverified sequence as optimal.

---

# 10. API contract

Version APIs under `/api/v1`. Use OpenAPI, schema validation, consistent errors and request IDs.

## 10.1 Location search
`GET /api/v1/locations/search?q=Hinjawadi&types=place,metro_station,bus_stop`

Response:
```json
{
  "results": [
    {
      "id": "loc_123",
      "name": "Hinjawadi Phase I",
      "type": "metro_station",
      "latitude": 18.0,
      "longitude": 73.0,
      "source": "verified_operator_dataset"
    }
  ]
}
```
Coordinates above are illustrative; production coordinates must come from verified data.

## 10.2 Journey planning
`POST /api/v1/journeys/plan`

Request:
```json
{
  "source": {"location_id": "source_id"},
  "destinations": [
    {"location_id": "destination_1"},
    {"location_id": "destination_2"}
  ],
  "visit_order": "fixed",
  "time": {
    "type": "depart_at",
    "value": "2026-12-04T09:00:00+05:30"
  },
  "optimization": {
    "primary": "cost",
    "secondary": "waiting_time",
    "cost_equivalence_band_inr": 0
  },
  "allowed_modes": ["metro", "bus", "auto", "walking"],
  "constraints": {
    "max_walking_distance_m": 1500,
    "max_transfers": null,
    "max_budget_inr": null
  }
}
```

Response (mock values only):
```json
{
  "journey_id": "journey_1001",
  "ranking_policy": ["cost", "waiting_time", "elapsed_time"],
  "visit_order": ["destination_1", "destination_2"],
  "optimization_exact": true,
  "routes": [
    {
      "route_id": "route_01",
      "total_cost_inr": 65,
      "elapsed_seconds": 4320,
      "waiting_seconds": 480,
      "walking_distance_m": 650,
      "transfer_count": 2,
      "legs": [],
      "warnings": []
    }
  ],
  "data_as_of": "2026-12-04T08:30:00+05:30"
}
```

## 10.3 Supporting endpoints
| Method and endpoint | Purpose |
|---|---|
| `GET /api/v1/locations/nearby` | Nearby stations/stops |
| `GET /api/v1/transport/metro/lines` | Metro line master |
| `GET /api/v1/transport/stops/{id}` | Stop/station details |
| `GET /api/v1/transport/alerts` | Service alerts |
| `GET /api/v1/fares/estimate` | Fare estimate |
| `GET /api/v1/journeys/{id}` | Retrieve journey |
| `POST /api/v1/journeys/{id}/recalculate` | Replan |
| `POST /api/v1/journeys/{id}/feedback` | Route/fare feedback |
| `GET /health` | Liveness |
| `GET /ready` | Dependency readiness |

---

# 11. Non-functional requirements

| ID | Requirement | Target / policy |
|---|---|---|
| NFR-001 | Responsive | Desktop, tablet, mobile browsers |
| NFR-002 | Route latency | p95 under 5 seconds for typical supported requests under agreed load |
| NFR-003 | Search latency | p95 under 2 seconds under agreed load |
| NFR-004 | Availability | Initial target 99.5% monthly |
| NFR-005 | Accessibility | WCAG 2.2 AA target |
| NFR-006 | Security | HTTPS, input validation, rate limits, secure secrets |
| NFR-007 | Privacy | No precise location retention by default |
| NFR-008 | Observability | Structured logs, metrics, traces and data freshness alerts |
| NFR-009 | Maintainability | Modular packages, typed contracts, automated tests |
| NFR-010 | Localization | English first; Marathi/Hindi-ready architecture |
| NFR-011 | Data integrity | Effective-dated source records and rollback |
| NFR-012 | Graceful degradation | Clearly warn or suppress routes when data is stale/unavailable |

Performance targets must be validated with realistic network sizes, traffic and concurrency.

---

# 12. Security, privacy and accessibility

## 12.1 Security
- TLS for all traffic.
- Server-side validation of all inputs.
- Rate limiting on search and planning endpoints.
- CORS allowlist.
- Secure HTTP headers.
- Secrets manager; never commit API keys.
- Restrict admin ingestion and tariff-editing functions.
- Dependency and container vulnerability scanning.
- Audit changes to fares, station status and feed configuration.

## 12.2 Privacy
- Basic journey planning works without sign-in.
- Geolocation only after explicit browser permission.
- Manual location entry always available.
- Avoid storing raw precise location history.
- If saved journeys are introduced, make retention/deletion explicit.
- Do not sell or expose individual travel patterns.
- Minimize telemetry and redact sensitive fields.

## 12.3 Accessibility
- Keyboard-operable location inputs and route cards.
- Screen-reader labels for mode, fare and status.
- Do not communicate transport mode by color alone.
- Contrast-compliant text and focus states.
- Accessible map alternative: textual route timeline.
- Walking distance and accessibility constraints clearly surfaced.
- Avoid time-critical instructions that rely only on animation or color.

---

# 13. Testing and acceptance

## 13.1 Core acceptance tests
| Test | Scenario | Expected |
|---|---|---|
| AT-001 | Single destination | At least one feasible route when network supports it |
| AT-002 | Fixed multi-stop | User order retained |
| AT-003 | Optimized multi-stop | Lower-cost feasible sequence found or approximation disclosed |
| AT-004 | Pink Line | Only verified operational stations/services used |
| AT-005 | District Court transfer | Transfer path and buffer included |
| AT-006 | PMPML | Only valid service-calendar trips used |
| AT-007 | Expired GTFS | Stale/expired service not silently used |
| AT-008 | Auto fare | Effective tariff and rounding rules applied |
| AT-009 | Last service missed | No impossible departure suggested |
| AT-010 | Walking constraint | Routes exceeding limit excluded or flagged |
| AT-011 | Closed station | Station excluded for affected period |
| AT-012 | No feasible route | Clear reason and editable constraints shown |
| AT-013 | Data provenance | Every route leg has source/freshness metadata |
| AT-014 | Cost ranking | Cheapest feasible route ranked first |
| AT-015 | Waiting tie-break | Lower waiting wins within configured fare equivalence |

## 13.2 Testing tools
- Backend: Pytest, HTTPX.
- Frontend: Vitest, React Testing Library.
- Browser end-to-end: Playwright.
- Accessibility: axe-core.
- Load: Locust or k6.
- GTFS validation: MobilityData GTFS Validator.
- Static checks: Ruff, mypy/pyright, ESLint, TypeScript.

## 13.3 Data quality tests
- Stop coordinates within expected geography.
- No duplicate stop IDs within feed version.
- Trip references resolve.
- Stop sequence is monotonic.
- Service dates cover requested journey date.
- Fare rules have no unintended overlapping validity windows.
- Station status source is current.
- Transfer edges are geographically plausible.
- Pedestrian edges do not traverse prohibited roads.

---

# 14. Delivery plan

Indicative 10–12 week MVP for a small experienced team, assuming data access and feed quality are sufficient. This is a planning estimate, not a guarantee.

| Phase | Indicative weeks | Deliverables |
|---|---:|---|
| 0. Discovery and data audit | 1 | Confirm data rights, feed quality, station status, fares |
| 1. Foundation | 1–2 | Repo, CI, database, geocoding, map and location search |
| 2. Data platform | 3–4 | Metro adapters, PMPML GTFS import, fare rules, OSM network |
| 3. Routing | 5–6 | Transit/road/walking integration, transfer feasibility, alternatives |
| 4. Optimization | 7–8 | Cost-first ranking, waiting tie-break, fixed and optimized stops |
| 5. UX integration | 9–10 | Results, map, timeline, responsive UI, feedback |
| 6. QA and pilot | 11–12 | Acceptance tests, data validation, deployment, commuter pilot |

## 14.1 Suggested team
- Product owner / domain analyst.
- UX/UI designer.
- Frontend engineer.
- Backend/geospatial engineer.
- Data/transport integration engineer (can be part-time).
- QA engineer.
- DevOps support (part-time).

A smaller team can combine roles, but data verification and QA must remain explicit responsibilities.

---

# 15. Deployment and operations

## 15.1 Initial deployment
- Frontend: static hosting/CDN.
- Backend: Docker container on managed container service or VM.
- Database: managed PostgreSQL with PostGIS.
- Cache: Redis.
- Ingestion worker: scheduled job/container.
- CI/CD: GitHub Actions.
- Monitoring: OpenTelemetry plus managed metrics/logs and error tracking.

Kubernetes is not required for the MVP.

## 15.2 Operational dashboard
Track:
- Last successful Metro data import by line/operator.
- Last successful PMPML feed import and validity.
- GTFS validation errors.
- Expired feed warnings.
- Fare-rule effective dates and review status.
- Station-status changes.
- Route calculation latency and failure rate.
- No-route rate.
- User-reported incorrect fares/routes.
- External geocoder/routing provider errors.

## 15.3 Degradation behavior
If a source is unavailable:
- Use the last known valid dataset only while its validity period still covers the requested date.
- Mark stale/estimated data.
- Suppress affected services if no valid data remains.
- Never fabricate live vehicle locations or arrival predictions.
- Explain why a route is unavailable.

---

# 16. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| No official/public transit API | Limited live accuracy | Schedule-first MVP; seek authorized integration |
| Community GTFS inaccuracies | Incorrect bus suggestions | Validate, compare with operator, report provenance |
| Pink Line station status changes | Invalid boarding suggestions | Effective-dated status and operator refresh |
| Fare tariff changes | Incorrect cost ranking | Effective-dated fare engine and manual approval |
| Poor pedestrian data | Unsafe/impossible transfers | Inspect key transfer paths and add QA |
| Geocoder ambiguity | Wrong origin/destination | User confirmation and map pin |
| Multi-stop combinatorial growth | Slow calculations | Limit stops, exact small-N solver, time-budgeted fallback |
| Map provider limits/cost | Service disruption/cost | Provider abstraction and usage monitoring |
| False real-time expectations | Loss of trust | Explicit scheduled/live/estimated labels |

---

# 17. Repository blueprint

```text
punemove/
  README.md
  LICENSES-AND-ATTRIBUTION.md
  docs/
    PRD-SRS-Technical-Specification.md
    DATA-SOURCES.md
    ARCHITECTURE-DECISIONS.md
    API-CONTRACT.md
    RUNBOOK.md
  assets/
    punemove-product-specification-poster.png
    ui-home-multi-destination.png
    ui-route-options.png
    ui-route-details.png
  frontend/
    src/
      components/
      pages/
      features/
      services/
      store/
      types/
      styles/
    tests/
  backend/
    app/
      api/
      adapters/
      ingestion/
      services/
      engines/
      models/
      repositories/
      schemas/
    tests/
  routing/
    otp-config/
    graph/
    optimizer/
    tests/
  data/
    sample-fixtures/
    schemas/
  infra/
    docker/
    compose/
    ci/
  scripts/
    validate_gtfs.py
    import_transport_data.py
```

## 17.1 Suggested implementation order
1. Build a data-source audit and sample feed fixtures.
2. Create canonical stop/station/route schema.
3. Import and validate one Metro line plus a small PMPML sample.
4. Prove a Metro-to-bus-to-walk route.
5. Add all three Metro lines and the full validated bus feed.
6. Add auto fare estimates and road routing.
7. Add cost-first route alternatives.
8. Add fixed and optimized multi-stop routing.
9. Build responsive screens and journey timeline.
10. Add observability, acceptance tests and pilot deployment.

---

# 18. Instructions for the software-building model

The following prompt is intended to be copied into the target coding model together with this specification and the `assets/` directory.

> You are the lead product engineer and software architect responsible for implementing PuneMove.
>
> Read the complete PRD/SRS and all supplied UI reference images before coding. Treat the specification as the product contract. Treat the images as visual references, not as authoritative transport data.
>
> **Confirmed product decisions**
> - Responsive web application/PWA.
> - Pune geography.
> - Metro Purple, Aqua and Pink lines; PMPML; auto-rickshaw; walking.
> - One source and one or more destinations.
> - Both fixed destination order and optimized destination order.
> - Lowest feasible monetary cost is the primary optimization objective.
> - Waiting time is the secondary objective.
>
> **Engineering constraints**
> - Use typed interfaces and modular architecture.
> - Prefer a modular monolith for MVP.
> - Use React + TypeScript for frontend and Python + FastAPI for backend unless you document a compelling alternative.
> - Use PostgreSQL + PostGIS for geospatial data.
> - Evaluate OTP2/RAPTOR for public transit and Valhalla or equivalent for road/pedestrian routing.
> - Keep fare logic, transport adapters and optimization independent.
> - Use effective-dated, source-attributed transport data.
> - Never hard-code unverified schedules, fares, station status or live vehicle positions.
> - Do not claim real-time integration without a working authorized feed.
> - Use mock fixtures only in development and label them clearly.
> - Do not build ticket purchasing or auto booking in MVP.
>
> **Execution method**
> 1. First produce an architecture decision record comparing OTP2 customization with a direct RAPTOR implementation.
> 2. Audit all available transport sources and document access, licensing, freshness and gaps.
> 3. Create the monorepo, CI, schema and local Docker environment.
> 4. Implement data validation and ingestion before relying on route results.
> 5. Build one end-to-end vertical slice: source → Pink Line → District Court transfer → another mode → destination.
> 6. Add Purple/Aqua, PMPML, walking and auto estimates.
> 7. Implement fixed-order and optimized-order journeys.
> 8. Build the responsive UI using the supplied visual references.
> 9. Implement automated acceptance tests and data-quality checks.
> 10. Provide a runnable README, environment-variable example, seed fixtures, migration commands and deployment instructions.
>
> Work in small verifiable milestones. At each milestone, run tests and report files changed, commands run, results, assumptions and unresolved blockers. Do not silently invent missing data. If a required external feed or credential is unavailable, implement a clearly labelled adapter interface and fixture-based test, and document exactly what is needed to activate it.
>
> **Definition of done:** A developer can clone the repository, start the application locally, load sample transport data, plan a fixed or optimized multi-destination Pune journey, compare cost-ranked alternatives, and inspect every route leg and its data provenance.

---

# 19. Final handoff checklist

Before passing the ZIP to the building model or engineering team, confirm that the package contains:
- This specification.
- UI reference board and individual screen mockups.
- Source register and data-validation warnings.
- Architecture and API contracts.
- Data model and routing requirements.
- Acceptance tests and implementation roadmap.
- Explicit model handoff prompt.

**Critical instruction:** The building model should begin with data validation and a vertical-slice proof of concept—not by generating a polished but non-functional map interface.
