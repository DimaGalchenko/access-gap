# AI_LOG

## Tools

OpenAI Codex helped write code and tests and review results
I reviewed the approach step by step and requested changes

## Key prompts

1. Clean the course data
   Codex drafted cleaning code and I asked to remove external data and unsupported corrections
2. Explain the index
   We compared formulas and settled on min of scaled distances times scaled population
3. Simplify the notebook
   Codex removed repeated outputs and combined duplicate functions after my feedback
4. Improve the EDA questions
   I asked to replace the example question with population versus remoteness

## Where AI was wrong

- Formula selection needed several revisions before we agreed on the final index
- One EDA question followed the assignment example too closely so we replaced it
- Data cleaning used external data and unsupported limits that I asked to remove
- The notebook had too much repeated code and output so we simplified it
- A library change was pushed before a successful run so we reverted it and checked the notebook
- The map background returned 403 so we switched to USGS tiles
