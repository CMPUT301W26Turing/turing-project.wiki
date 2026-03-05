## Project Notes
### Project goal (inferred)
Build a working project in phases, ship a demo, then improve quality with structure + unit tests + better data modeling
Deliverables & timeline (inferred from the talk)
- Demo first: get something working end-to-end
- Then continue with Part 1 / Part 2 / Part 3 style milestones
- After feature milestones, spend time on:
  - refactoring
  - unit testing
  - edge-case handling
  - cleanup + documentation
### Testing expectations
Why unit tests matter
- Unit tests protect you when you refactor or add features
- Without tests, later changes become risky and debugging gets slower
### What to test
- Not only “happy path”
- Also:
  - edge cases
  - invalid inputs
  - boundary conditions
  - failure scenarios
### Practical workflow
- Write tests as you build modules (don’t postpone to the end)
- Run tests frequently (before pushing / before demo)
- If available, integrate tests into CI
### Code structure guidance
- Keep code modular: separate responsibilities into components/classes
- Avoid scattering the same logic across multiple files
- Design so that new features don’t require rewriting everything
### Data modeling guidance (strong theme)
Don’t duplicate data
- Avoid storing the same info in multiple places.
- Duplicates lead to inconsistency and “which one is correct?” bugs
Prefer references
- Store a single source of truth
- Use IDs / references to connect related data instead of copying fields everywhere
- Think “normalized data” where appropriate
### Common pitfalls to avoid
- “We’ll add tests later” (later usually never comes)
- Over-engineering too early
- Under-engineering so the project becomes unmaintainable
- Duplicating data structures across modules
### Action items (what you should do next)
- Make sure the demo path works end-to-end
- Identify core modules and add unit tests for each
- Add tests for edge cases
- Review data structures and remove duplication (switch to ID/reference).
- Refactor after tests exist (tests = safety net)
### Reconstructed Spoken English (More “as said” / conversational)
- This is about making the project more stable and easier to maintain
- Unit tests are a big deal -- if you change something and it breaks, tests will tell you immediately
  - Don't test the normal cases, also test edge cases, weird inputs etc
  - failure paths — because that’s where things usually go wrong
- Do not leave testing until the end, -- later turns into never
- For the project workflow, get the demo working first. Just make sure you’ve got something end-to-end. Then you can iterate — like part 1, part 2, part 3 — and clean things up as you go.
- For data design: try not to store the same information in multiple different places. It will get messy fast. Store it once, and reference it — like using an ID. Otherwise you’ll end up with inconsistent data and you won’t know which one to trust
- Keep the code modular too. If you hard-code stuff all over the place, then every change becomes painful
- Make it work first, then make it clean — but don’t make it impossible to clean