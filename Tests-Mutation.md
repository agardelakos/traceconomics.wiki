# Mutation testing

> Generated, do not edit. Made from the mutation testing runs on the branch test-history, on every update of the wiki.

Coverage says which lines a test runs; mutation testing says whether the tests would notice those lines going wrong. [mutmut](https://github.com/boxed/mutmut) changes the code of `src/traceconomics/engine` in small ways, one at a time (a `<` for a `<=`, a `break` for a `continue`), and runs the tests that run the engine on each. A change some test notices is *killed*; one no test notices *survived*: either the tests miss something, or the change behaves the same as the code. Started by hand (the `showcase` workflow), not on every push.

## Newest run

**Score: 100.0%** of 269 changes killed (killed or timed out, of those tested), from commit [`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0). Results: killed 269.

> The engine's code has changed since this run: the result may no longer hold.

## Score over time

<picture><source media="(prefers-color-scheme: dark)" srcset="tests-mutation-score-dark.svg"><img src="tests-mutation-score-light.svg" alt="Line chart: the mutation score of each run" width="880"></picture>

| Run | Commit | Changes | Killed | Survived | Score |
|---|---|--:|--:|--:|--:|
| – | [`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0) | 269 | 269 | 0 | 100.0% |

## Survivors

None: the tests noticed every change.
