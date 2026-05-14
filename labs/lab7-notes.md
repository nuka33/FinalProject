# Lab 7 Notes

## Lab Focus
This lab focused on autonomous agent workflows and multi-agent orchestration.

## What I Did
I used a Plan, Execute, Verify, and Report process for a multi-sorted list merger. I also performed QA/debugging analysis on JavaScript and used an Agent A/Agent B workflow for weighted statistics refinement.

## AI Tool Used
Codex and Copilot-style workflow

## Main Prompts Used
- Plan and implement a min-heap algorithm for merging K sorted lists.
- Verify the algorithm line by line and identify edge cases.
- Generate QA tests for reliability and security boundaries.
- Analyze a JavaScript `mapUsersById` bug.
- Use Agent B to generate edge-case tests for `calculate_weighted_stats`.
- Use Agent A to refine the implementation based on Agent B findings.

## Code or Output Evidence
- Min-heap merge algorithm used `O(N log K)` time complexity.
- QA analysis found an off-by-one bug in `mapUsersById` caused by `i <= users.length`.
- Agent B test findings included empty arrays, mismatched lengths, zero/negative weights, huge values, `nan`, `inf`, `None`, and non-numeric strings.
- [Placeholder: Add screenshot or transcript of the agent workflow if needed.]

## Challenges
The main challenge was controlling autonomous workflows so that the output stayed useful and evidence-based. The lab showed that generated code can look nearly correct while still failing because of hidden edge cases.

## What I Learned
I learned that agent workflows need structure. Planning, verification, testing, and reporting roles make AI-assisted work more reliable than asking one model to generate code without review.
