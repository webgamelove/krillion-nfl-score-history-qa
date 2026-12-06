# Krillion NFL score history checks

In [Krillion NFL](https://krillionnfl.org/), an accepted answer earns its assigned points. A skipped or expired round earns zero. Across seven rounds, the maximum is 700. Daily stores the first completed score separately from the best score so a replay can improve the best while preserving the first.

## Run a small QA example

Save this block as `score-history.mjs` and run `node score-history.mjs`. The example uses synthetic points and completion IDs, with no game questions or player names.

```js
import assert from 'node:assert/strict';

const score = points => points.reduce((total, value) => total + value, 0);
const records = new Map();

function recordRun(key, id, points) {
  const previous = records.get(key);
  if (previous?.ids.includes(id)) return previous;

  const total = score(points);
  const next = {
    first: previous?.first ?? total,
    best: Math.max(previous?.best ?? total, total),
    ids: [...(previous?.ids ?? []), id].slice(-100),
  };
  records.set(key, next);
  return next;
}

const daily = 'daily:2026-01-08';
const unlimited = 'unlimited:fixture-edition';
const first = recordRun(daily, 'a', [0, 70, 50, 100, 20, 0, 60]);
assert.deepEqual(first, { first: 300, best: 300, ids: ['a'] });

const replay = recordRun(daily, 'b', [100, 90, 100, 70, 70, 40, 80]);
assert.deepEqual(replay, { first: 300, best: 550, ids: ['a', 'b'] });
assert.equal(recordRun(daily, 'b', Array(7).fill(100)), replay);

const practice = recordRun(unlimited, 'c', Array(7).fill(100));
assert.deepEqual(practice, { first: 700, best: 700, ids: ['c'] });
assert.equal(records.get(daily).best, 550);

console.log('Five score history checks passed.');
```

## What to look for

- A completion feeds the seven round values into a sum. The code above starts after the game has already decided each round's points.
- A replay updates the best score independently of the first. Reprocessing a recent completion ID should leave both scores and the recorded run count alone. The game's storage retains the latest 100 IDs for each record.
- Keep Daily and Unlimited records separate. Daily follows the date in `America/New_York`. Versioned Unlimited records use the active question-bank edition.

The model checks score history after a round. It leaves live answer validation and the timer to the game. [Official scoring guide](https://krillionnfl.org/scoring)
