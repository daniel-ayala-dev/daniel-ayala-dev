# Daniel Ayala

I build tools to help analysts decide which security alerts belong together and where to start an investigation.

I’m a third-year B.Sc. student in Computer Science at Holon Institute of Technology (HIT) and a participant in the Atidim for Industry and High-Tech excellence program. I’m looking for student or entry-level roles in security operations, detection engineering or software development in Israel.

[LinkedIn](https://www.linkedin.com/in/danielayalla/) · [Try the security lab](https://daniel-ayala-dev.github.io/SentinelFlow/) · [Watch the 30-second walkthrough](https://daniel-ayala-dev.github.io/SentinelFlow/SentinelFlow.mp4)

## SentinelFlow

**Ten services time out at once. Where should an analyst look first?**

I built [SentinelFlow](https://github.com/daniel-ayala-dev/SentinelFlow) to collect Windows events, correlate alerts and investigate incidents. In one lab scenario, a database refused connections and ten dependent services timed out. I used breadth-first search to trace the dependency graph and flag the database as the likely starting point for investigation.

- **Detection.** A sliding window grouped 47 failed sign-ins from one address in five minutes into one incident.
- **Investigation.** The Windows agent records access to decoy files. I correlate those events with process activity to help an analyst identify what opened a file.
- **Testing.** GitHub Actions runs Python tests, builds the React dashboard and checks event delivery through Redis Streams and PostgreSQL in Docker.

[Explore three simulated cases](https://daniel-ayala-dev.github.io/SentinelFlow/) · [Read the detection code](https://github.com/daniel-ayala-dev/SentinelFlow/blob/main/backend/detection.py) · [View CI results](https://github.com/daniel-ayala-dev/SentinelFlow/actions/workflows/checks.yml)

## Household

I’m also developing [Household](https://github.com/daniel-ayala-dev/household-showcase), a Hebrew and English mobile app for shared expenses. The case study explains how I separate who paid a bill from who owes a share and keep receipts private across households.

## Technical background

- **Languages** — Python, TypeScript, Java and C
- **Applications and data** — FastAPI, React, React Native, PostgreSQL and Redis
- **Foundations** — Algorithms, data structures, databases and operating systems
