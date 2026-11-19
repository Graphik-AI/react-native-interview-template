# On-Call Incident Queue — Production Triage Exercise

**Timebox:** 2 hours · **Follow-up:** 30-minute pairing and walkthrough

You have inherited a single-screen React Native on-call incident triage app (`IncidentQueueScreen`). It runs and passes its smoke tests, but on-call engineers have filed a cluster of production bug reports.

Your goal is to **reproduce, diagnose, and fix the underlying root causes**, add regression tests for the bugs you fix, and then ship **one small feature** on top of the stabilized screen.

> **AI tools:** Coding assistants (Cursor, Copilot, Claude, etc.) are allowed for the code. Treat this like a real production incident: reproduce issues, verify root causes, and keep your code clean enough to explain and extend live in our 30-minute review. `DECISIONS.md` is the exception: write that file yourself. Do not generate it with an assistant.

---

## Getting Started

```bash
npm install
npx expo start
npm test
npx tsc --noEmit
```

- `npx expo start` runs in Expo Go, iOS Simulator, or Android Emulator—no native build or `ios/` / `android/` folder is required.
- Keep the single-screen entry (`App.tsx` → `IncidentQueueScreen`). Do not migrate to Expo Router; tests mount `IncidentQueueScreen` directly.
- `npm test` runs `__tests__/IncidentQueueSmoke.test.tsx` (plus any tests you add) and must stay green.

---

## Part 1: Production Bug Reports *(Core Focus)*

Engineers using the screen have reported the following issues so far:

1. **Search results look wrong**
   The incidents on screen sometimes don't match the text in the search box. It doesn't happen on every search.
2. **A triage note showed up on the wrong incident**
   After writing a note on one incident and moving around the list, that note was open on a different incident.
3. **The queue feels sluggish**
   The list hitches while you're just looking at it, and saving one incident makes the whole screen stutter.
4. **Saved incidents don't all stick**
   After saving a few incidents and reopening the app, some of those saves are gone.
5. **Coming back to the app shows a different queue**
   After leaving the app and returning, the list doesn't match the view that was on screen before.

**Keep digging:** These are only the tickets filed so far—while auditing the codebase, look out for any other lifecycle, memory, or concurrency bugs you can find and fix those too.

Add focused Jest regression tests covering the bugs you fix.

---

## Part 2: Small Feature — Acknowledge

Once the screen is stable, add a one-tap **Acknowledge** action for incidents that are still open.

---

## Where to Spend Your Time

- **What we evaluate:** Root-cause diagnosis, a queue that stays correct and responsive in real use, clean modular TypeScript, and focused regression tests.
- **Out of scope:** Visual redesigns, navigation refactors, modifying the mock services' core contracts (`incidentApi`, `alertFeed`), or adding heavy dependencies.
- **Pre-installed libraries:** `@shopify/flash-list`, `@react-native-async-storage/async-storage`, `zustand`, `react-native-reanimated`, and `react-native-gesture-handler` (initialized in `index.ts`). They run in Expo Go. Use what you need from this set.

---

## Contracts to Preserve

### Required `testID`s

Automated tests query these directly—keep them intact:

| `testID` | Element |
| --- | --- |
| `search-input` | Search input |
| `severity-filter-<ALL\|P1\|P2\|P3>` | Severity filter pills |
| `bookmarked-only-toggle` | Saved-only filter toggle |
| `live-alert-count` | Live alert counter text in header |
| `incident-list` | `FlashList` container |
| `incident-row-<id>` | Row container (e.g., `incident-row-INC-001`) |
| `status-badge-<id>` | Status badge showing `OPEN`, `ACK`, or `RESOLVED` |
| `bookmark-button-<id>` | Save/Saved bookmark button |
| `expand-button-<id>` | Toggle details & draft note |
| `note-input-<id>` | Triage note `TextInput` inside expanded row |

### Services (`src/services/`)

Keep consuming `incidentApi` and `alertFeed` rather than bypassing them with static local data:

- `incidentApi` (`src/services/incidentApi.ts`): `getSeedIncidents()`, `searchIncidents(query)`, `acknowledgeIncident(id)`.
- `alertFeed` (`src/services/alertFeed.ts`): `subscribe(listener)`, `getListenerCount()`, `start()`, `stop()`, `emit(event)`.
- Bookmark persistence uses `@react-native-async-storage/async-storage` (keep key `incident_queue:bookmarks` if you refactor storage helpers).

---

## Project Layout

```text
App.tsx                              Root wrapper
jest.setup.js                        Jest mocks for AsyncStorage & FlashList
src/
  types/incident.ts                  Incident, Severity, LiveAlertEvent
  data/seedIncidents.ts              60 seeded on-call incidents
  services/incidentApi.ts            In-memory mock API
  services/alertFeed.ts              In-process live alert pub/sub
  format/time.ts                     Relative timestamp formatter
  context/QueueContext.tsx           Current state & side effects
  components/IncidentRow.tsx         List row component
  screens/IncidentQueueScreen.tsx    Main triage screen
__tests__/IncidentQueueSmoke.test.tsx
DECISIONS.md                         Short write-up for the review session
```

---

## Before You Submit

1. Verify `npx tsc --noEmit` and `npm test` both pass cleanly.
2. Fill in `DECISIONS.md` yourself, in your own words. Do not generate it with an assistant. We use it to see how the work happened, and we will walk through it in the 30-minute review.
