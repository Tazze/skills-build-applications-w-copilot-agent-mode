# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Use React route components for the four capabilities, with the shared API client for relative `/api` requests. Each component should own its loading, empty, success, and accessible error states while keeping API and presentation logic separate.
- Logic tier decision: Keep Express routes thin and place validation and business behavior in `octofitService.ts`. Routes will translate service results and errors into JSON responses; malformed or missing resources will produce deliberate 4xx responses, while unexpected failures use the existing error middleware.
- Data tier decision: Define required Mongoose fields and references in the four models, default team members to an empty array, and keep seed records stable and idempotent. The seed will upsert demo users, teams, activities, and workouts without clearing or overwriting unrelated records.
- Activity tracking approach: Validate `userId`, `teamId`, `type`, and `minutes` before writing. Reject malformed IDs, missing references, invalid types, and non-positive/non-numeric minutes with a 400-range response. Create points from the accepted minutes and set `occurredAt` to the creation time.
- Team management approach: Require a name and mascot in the Team model and reject team creation without a name with `400`. Preserve submitted members as ObjectId references, default missing members to `[]`, and return serialized team data from list/create responses.
- Leaderboard approach: Aggregate Activity records by team, sum `points`, sort descending, and assign a 1-based rank. Return only `teamName`, `totalPoints`, and `rank`; include teams only when they have points or handle an empty result as `[]`.
- Workout suggestions approach: Find the user by normalized email and return a 404 when no user exists. Prefer a workout whose focus matches the user's fitness goal or recent activity type, then include a human-readable reason based on that goal or activity. If no focused match exists, return a deterministic fallback such as the workout matching the user's goal.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Runs the Mongoose data contract, including required fields, team member defaults, and idempotent seed behavior.
  - A failure means the model or seed layer does not yet satisfy data invariants or seed fixtures are not stable/preserved.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Runs create/list, validation, leaderboard, and workout-suggestion contract tests against an in-memory MongoDB.
  - A failure means one or more service implementations, routes, or HTTP error responses do not satisfy the API contract.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Runs route rendering and mocked API contract tests, including loading, empty, success, and accessible error states.
  - A failure means a presentation component is not fetching or displaying the expected capability data correctly.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Runs the TypeScript compiler without emitting JavaScript.
  - A failure means the backend has a type or TypeScript configuration issue that could affect route/service/model integration.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Runs the frontend TypeScript check and Vite production build.
  - A failure means the React components, API types, routing, or build configuration do not compile successfully.

Run the data test, API test, and frontend test before builds. After each implementation tier, rerun only the smallest covering command first, then run the remaining checks after all tiers are complete.
