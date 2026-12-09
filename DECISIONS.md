# Decisions

Answer these before the review. A short paragraph each is enough. We will walk through them live.

## 1. Root causes found

List all the bugs you found in the starter screen (both the reported tickets and any additional issues you uncovered while auditing the code) and briefly note how you reproduced or verified each one.

### Ticket 1: Search snaps back to old results

**What happened:** When I typed quickly in the search box, the right results showed for a moment, then the list switched back to results for an earlier keystroke.

**Why:** Every keystroke started a new search, but the old searches were never cancelled. The mock API answers short queries slowly (280 ms for 1–2 letters) and longer ones quickly (45 ms). So when I typed `pay`, the search for `pay` finished first, and then the older, slower search for `pa` finished later and overwrote the list.

**How I reproduced it:** I typed `pay` quickly in the simulator. The Payment incidents appeared, then the list changed to include unrelated "read path" incidents, which match `pa` but not `pay`.

**How I verified the fix:** `__tests__/SearchRegression.test.tsx` makes the search for `a` slow and the search for `auth` fast, types both, and checks that only the two auth incidents (INC-002 and INC-003) are shown. INC-001 matches `a` but not `auth`, so if it appears, the old results came back. The test fails without the fix and passes with it.

### Found while fixing ticket 1: "Searching..." could get stuck

The same code had no error handling. If a search failed, the "Searching..." label never went away. I added a `.catch` that turns it off when a search fails. Not covered by a test yet.

## 2. State architecture and render isolation

How did you restructure state, context/store subscriptions, and list rows to eliminate unnecessary re-renders and FlashList cell state leaks?

## 3. Async safety and optimistic updates

How did you make async operations and the new optimistic Acknowledge flow safe under rapid taps, slow networks, or failures?

### Search requests

Each search now gets its own cancel handle (`AbortController`). When the user types another letter, React runs the cleanup for the previous search before starting the new one, and that cleanup cancels the old request. So only the latest search can update the list, however slow or fast each response is.

A cancelled search ends with an `AbortError`. That is expected, so the code ignores it. Any other error is a real failure, so the code turns off the "Searching..." label.

I chose cancelling over debouncing (waiting until the user stops typing). Debouncing would make the problem rarer, but a slow response could still arrive late and overwrite newer results. Cancelling makes that impossible.

## 4. AI usage note

Where did an assistant accelerate your triage, and where did it miss an interaction or suggest a flawed fix that you had to override?
