# Copilot Instructions for AI Agents

## Project Overview
This codebase contains algorithmic exercises written in pseudo-code (ALGOL-like syntax) for educational purposes. The main file, `TEST.ALGO`, demonstrates sentence analysis: counting characters, words, and vowels in user input.

## File Structure
- All logic is contained in single `.ALGO` files. No external dependencies or build systems are present.
- There are no tests, scripts, or configuration files. The workspace is minimal and focused on algorithmic logic.

## Coding Patterns
- Use clear variable declarations at the top of each algorithm block.
- Input is read character-by-character using `READ ch` and processed in a loop until a period (`.`) is encountered.
- Word counting is performed by detecting transitions from non-space to space characters.
- Vowel counting uses membership checks against a set of characters.
- The last word is counted after the loop if it was not followed by a space or period.

## Conventions
- Comments use `//` and are placed inline for clarity.
- Variable names are descriptive and use lowerCamelCase.
- All logic is contained within a single `ALGORITHM ... BEGIN ... END` block.
- No external libraries or modules are referenced.

## Example: Sentence Analysis
See `TEST.ALGO` for a complete example of counting length, words, and vowels in a sentence. Use this as a template for similar algorithms.

## Guidance for AI Agents
- Focus on algorithmic logic and clarity; avoid adding unnecessary complexity.
- When creating new algorithms, follow the structure and commenting style of `TEST.ALGO`.
- If expanding the codebase, keep each algorithm self-contained in its own `.ALGO` file.
- No build, test, or debug workflows are present; manual inspection is required.

## Key File
- `TEST.ALGO`: Main example of sentence analysis logic and project conventions.

---
If any conventions or workflows are unclear, please request clarification or examples from the user.