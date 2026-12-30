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

Codex introduced unsupported geographic bounds and an area limit
I asked to remove them

It pushed a library change before a successful run
We restored our distance function and ran the notebook and tests

The first map background returned 403
Codex replaced it with USGS tiles
