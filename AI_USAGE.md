# AI Usage

## Tools

- ChatGPT: Used to understand the requirements, discuss the API design, explain implementation details, and troubleshoot issues.
- Claude through OpenCode: Used to explore the repository, assist with implementation, and review code.
- I reviewed the generated code and checked the implementation against the task requirements and tests.

## What AI got wrong

- AI initially relied on the standard `httpx` package assumption, while this project uses `httpx2`. I checked the repository's requirements and verified the correct dependency before relying on the test setup.
- AI-generated suggestions were not accepted blindly. I checked the implementation against the API contract, ADRs, and test results, especially for cursor pagination and domain transition rules.

## In my own words

**1. Why does listParcels need a cursor rather than an offset?**

Because parcels can change their state while the courier is moving through the pages. Offset pagination can skip or repeat parcels when the list changes, while a cursor keeps pagination tied to the original snapshot.

**2. Which of your four operations would break the courier app if you renamed one field, and who would have to approve that change?**

The `recordParcelEvent` operation would break if I renamed the `type` field in its request body, because the courier app sends that field to record delivery events. The courier app team would have to approve the API contract change before we rename it.