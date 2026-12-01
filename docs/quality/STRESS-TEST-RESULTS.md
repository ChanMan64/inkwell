# Stress Test Results

Ran `load-tests/feed-stress.k6.js` against the staging deployment
(`https://inkwell-staging-i4ep.onrender.com`) on 2026-12-01. The test ramps
from 20 to 100 to 300 virtual users over two minutes and then back down.

## Results

- 7102 requests sent, 0 failed. Every request to `/api/posts` still returned 200
  even at 300 virtual users, so staging never actually broke.
- Latency is where it gave out. Median response time was about 205 ms, but the
  P95 was 2.7 s and the slowest request took 3.3 s. The 20 user load test on the
  same server had a P95 of about 300 ms, so somewhere in the 100 user stage the
  P95 crossed the 500 ms goal and never came back under it.
- Throughput topped out around 59 requests per second.

## Takeaway

Inkwell's free Render instance stays up past 300 concurrent users but gets slow
well before that. The single free instance's CPU is the likely bottleneck, since
the shared database never returned errors. For the expected 20 user traffic this
is fine. If real traffic ever gets near 100 concurrent readers, the first fix
would be a bigger instance or caching the feed query, not more database work.
