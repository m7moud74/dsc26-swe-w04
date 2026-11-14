# AI Usage

## Tools

- ChatGPT: Used to understand requirements, discuss implementation decisions, review code, and troubleshoot issues.
- Claude through OpenCode: Used to assist with implementation and testing.
- pytest: Used to run the test suite and verify the implementation.
- I reviewed the generated code and checked it against the task requirements.

## What AI got wrong

- AI-generated code and suggestions were not accepted blindly. I reviewed the implementation against the requirements and checked the behavior through tests.
- I paid particular attention to transaction boundaries, idempotency, authorization, and rate limiting because mistakes in these areas could affect customer balances or expose account information.

## In my own words

**1. Why does a transfer to someone else's account return 404 and not 403?**

Returning 404 hides whether another customer's account exists. This prevents someone from discovering valid account IDs that do not belong to them.

**2. What would happen to a customer if your idempotency record were written in a separate transaction after the transfer?**

If the transfer succeeds but saving the idempotency record fails, a retry may execute the same transfer again. The customer could be charged twice because the system has no record that the first request already succeeded.