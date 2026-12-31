# Rate Limiter Lab

Compare fixed-window, sliding-window, and token-bucket behavior by sending simulated traffic through the Command Center.

Learning goals:

- Understand burst handling and fairness.
- Observe allowed vs rejected requests.
- See how cache availability and injected latency affect p95 latency.
- Connect admin commands to audit-style events and metrics.

## Can five requests get through in 100 milliseconds?

Give one principal **3 requests per 6 seconds**. Start each algorithm with fresh state. Send one request at 0 s, two at 5.9 s, three at 6 s, and one at 8 s. Each mark below represents one call to [`RateLimiterService.allow`](../backend/architect-lab-api/src/main/java/com/architectlab/rate/RateLimiterService.java). `Y` means allowed and `-` means rejected.

```text
Time (s)         0     5.9   6.0   8.0
Requests         1      2     3     1
FIXED_WINDOW     Y     YY    YYY    -
SLIDING_WINDOW   Y     YY    Y--    -
TOKEN_BUCKET     Y     YY    Y--    Y
```

### Fixed window

```text
0 s   [use 1 ........ use 2] 6 s   [use 3 ... full]
```

The first request starts this principal's window. In `fixedWindow`, the first request at or after expiry starts another window with a fresh counter. The two requests at 5.9 s and all three at 6 s pass. That is the five-request burst.

### Sliding window

```text
Accepted times at 5.9 s    [0, 5.9, 5.9]
At 6 s, drop 0 and add 6   [5.9, 5.9, 6]
```

`slidingWindow` removes timestamps at or before the cutoff. At 6 s only one slot opens. The next two slots open at 11.9 s. Rejected requests do not extend the wait.

### Token bucket

```text
Time            0 s         5.9 s        6 s          8 s
Tokens          3 -> 2      3 -> 1       1.05 -> .05  1.05 -> .05
```

`tokenBucket` starts full. `refill` credits half a token per second on each call, capped at three. A request costs one whole token. At 8 s enough credit has accrued to let another request through even though the sliding window is still full.

## Choosing a policy

| Policy | State per principal | Burst and fairness tradeoff | Typical use |
| --- | --- | --- | --- |
| Fixed window | Start time and counter | Timing requests across a reset can give a caller a short-term advantage. | Simple interval quotas |
| Sliding window | Up to one timestamp per allowed request in the window | A rolling cap prevents the reset advantage. A burst can still consume every available slot. | Strict rolling API limits |
| Token bucket | Balance and last refill time | Idle callers can spend saved capacity in a burst. Sustained traffic is paced by the refill rate. | Interactive traffic with occasional spikes |

The three maps live in memory and track each principal separately. The [traffic command loop](../backend/architect-lab-api/src/main/java/com/architectlab/command/CommandService.java) uses up to 25 principal names, so its aggregate counts can exceed a single principal's quota.
