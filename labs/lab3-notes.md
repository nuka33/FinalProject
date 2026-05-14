# Lab 3 Notes

## Lab Focus
This lab focused on reviewing, refining, and taking ownership of AI-generated code.

## What I Did
I reviewed a generated CSV grade-processing script, generated and refactored a password strength validator, and created unit tests for the validator.

## AI Tool Used
AI coding assistant

## Main Prompts Used
- Write a Python script that reads a CSV of student grades, drops the lowest score, and calculates final averages using only standard libraries.
- Write a password strength validator checking length, uppercase, lowercase, numbers, and special characters.
- Review the validator for readability, structure, and maintainability.
- Refactor the validator into helper functions.
- Write `unittest` tests for valid passwords, missing requirements, empty strings, Unicode characters, and long passwords.

## Code or Output Evidence
- The CSV script followed the standard-library requirement and calculated final averages.
- The password validator was refactored into smaller helper functions.
- Unit tests were generated for normal and edge cases.
- All tests executed successfully according to the lab report.
- [Placeholder: Add code excerpt from password validator and test output if needed.]

## Challenges
The AI added extra features such as input validation and command-line argument handling that were not directly requested. These were useful, but they showed that AI may add assumptions that still need review.

## What I Learned
I learned that AI-generated code should be treated as a draft. I need to check the original intent, review structure, refactor for maintainability, and validate behavior with tests before accepting the work.
