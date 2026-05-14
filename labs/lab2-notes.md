# Lab 2 Notes

## Lab Focus
This lab focused on evaluating AI-generated code using software quality tools and comparing outputs from different AI models.

## What I Did
I generated object-oriented Tic-Tac-Toe implementations with ChatGPT, Gemini, and Claude. I manually reviewed the designs and evaluated each version using Pylint, Radon, and Lizard.

## AI Tool Used
ChatGPT, Gemini, and Claude

## Main Prompts Used
- Use the same object-oriented Tic-Tac-Toe prompt for each model.
- Evaluate the generated code for functionality, object-oriented design, readability, maintainability, and complexity.

## Code or Output Evidence
- ChatGPT Pylint score: 8.96/10.
- Gemini Pylint score: 8.17/10.
- Claude Pylint score: 9.35/10.
- Radon results: ChatGPT mostly A with one B, Gemini all A, Claude mostly A with a few B grades.
- Lizard results: ChatGPT moderate complexity, Gemini very low complexity, Claude higher complexity.
- [Placeholder: Add screenshots from the Lab 2 report if needed.]

## Challenges
The main challenge was comparing code fairly. Claude had the highest score and strongest design, but it was also more complex. Gemini was simple and readable but less modular. ChatGPT gave the best balance between readability and design.

## What I Learned
I learned that working code is not always the best code. Quality tools help make AI code evaluation more objective and help identify tradeoffs between simplicity, structure, and maintainability.
