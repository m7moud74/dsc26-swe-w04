# AI Usage

## Tools

- ChatGPT: Used to read the task and SPEC.md, discuss edge cases, and review the test plan.
- Claude through OpenCode: Used to draft the unit, API and contract tests and to run `pytest` while iterating.
- pytest and jsonschema: Used to run the suite and validate transfer-card responses against the provided schema.

## What AI got wrong

- The first version of `AI_USAGE.md` was left over from the Week 3 wallet task: it talked about transfers to another customer's account, idempotency records and 404 versus 403. That has nothing to do with Nour transfers, so I replaced it with Week 4 answers about mutants, problem types and the actual test suite.
- The first draft of the tests checked mostly happy paths and status codes. It did not send a disallowed CORS origin, so a mutant that changed the allowed origins to `*` would still have passed. I added an explicit `https://evil.example` request that asserts the origin is not echoed and is not `*`.
- An early inbox test only checked that the response contained cards, not their order. I added cases with different priorities so the urgent/high/normal ordering and request order within a priority are actually exercised.

## In my own words

1. Pick one mutant your first draft of tests did not kill. Why not, and what did you add?

   My first draft missed the CORS mutant that changes the allowed origins to `*`. I had only checked that the two allowed origins were accepted, so `*` would also have passed. I added a test that sends `Origin: https://evil.example` and asserts the response does not echo that origin and is not `*`, which kills the mutant.

2. Why is a test that only asserts `status_code == 409` weaker than one that asserts the problem type?

   A 409-only test passes for any conflict, so it cannot tell "not pending" from "below reserve" or from a wrong conflict condition. Asserting the problem `type` (and the `application/problem+json` media type) pins the exact rule that failed and kills mutants that keep the status code but change the reason.
