## How To Get The Most Out Of Vibe Coding

**One-line thesis:** Vibe coding gets dramatically better when you make the LLM follow the disciplined processes a good professional software engineer would use — planning, version control, tests, and resetting instead of patching.

**Key insights (3-6):**
- **The best vibe-coding techniques are just good software-engineering techniques.** Some object "that's not vibe coding, that's just software engineering" — Tom (YC partner) calls that beside the point; the goal is the best result. It's like prompt engineering 1-2 years ago: new tricks discovered weekly and shared on social.
- **Re-prompting on a dirty codebase accumulates "layers and layers of crust."** When you prompt 4-5-6 times to fix something, the LLM piles on bad code instead of finding the root cause. The fix: once you discover the working solution, `git reset` and feed that clean solution to the AI on a fresh codebase.
- **High-level integration tests beat low-level unit tests for catching LLM misbehavior.** LLMs have a bad habit of making unnecessary changes to unrelated logic — you tell it to fix one thing and it changes something elsewhere for no reason. End-to-end tests that simulate clicking through the app catch these regressions so you know to reset.
- **The error message alone is often enough.** Tom's first move on any bug is to paste the raw error (server log or JS console) straight back into the LLM with no explanation — often sufficient to fix it. He predicts tools will soon ingest logs and headless-browser errors directly, making humans-as-copy-paste-machines obsolete.
- **Training-data density determines AI performance per language/framework.** The AI was "blown away" good at Ruby on Rails — a 20-year-old framework with strong conventions, so Rails codebases look alike and there's tons of consistent high-quality training data. Friends had less success with Rust or Elixir, where there's less training data.
- **LLMs are a general dev assistant, not just a code writer.** Claude Sonnet 3.7 configured Tom's DNS and set up Heroku hosting via CLI ("a DevOps engineer for me... 10x"); ChatGPT made a favicon image and Claude wrote a throwaway script to resize it into the six formats needed.

**Actionables (3-7):**
- Pick your tool by experience: never-coded → Replit or Lovable (great UIs, but backend logic changes bizarrely when you tweak a button); rusty/experienced → Windsurf, Cursor, or Claude Code.
- Before writing code, co-write a comprehensive plan in a markdown file in the project folder. Mark some features "won't do — too complicated," keep an "ideas for later / out of scope" section. Implement section by section ("let's just do section two right now"), test, commit, then have the AI mark that section complete. Don't expect one-shotting of complex products.
- Use Git religiously: start every new feature from a clean slate so you can `git reset --hard HEAD` and "roll the dice again" when the AI goes "off on a vision quest." Don't trust the tools' built-in revert yet.
- For gnarly bugs: ask the LLM to think through 3-4 possible causes before writing code; reset after each failed attempt; add logging; switch models (Sonnet 3.7 / OpenAI / Gemini) since different models succeed where others fail.
- Download API docs into a subdirectory and instruct "read the docs before you implement" (more accurate than pointing at web docs; MCP servers for docs felt like overkill). Write a rules/instructions file (cursor rules, windsurf rules, CLAUDE.md) — some founders write hundreds of lines.
- For complex new features, build a standalone reference implementation in a clean codebase (or download one from GitHub), then point the LLM at it to re-implement inside your larger project. Keep files small and modular with clear API boundaries.
- Use screenshots (paste UI bugs or design inspiration) and voice — Tom uses Aqua (a YC company) to input at ~140 wpm, double his typing speed; wrote the whole talk with it. Refactor frequently once tests are green.

**Counterintuitive / commonly-ignored point:** When a fix isn't working, the instinct is to keep prompting — that's exactly wrong. Resetting to a clean state and re-prompting once beats stacking five patches, because the model patches symptoms rather than understanding the root cause.

**Skip-worthy?** No — concrete, tactic-dense, and reflects real hands-on experimentation. Note model names (Sonnet 3.7, GPT-4.1, Gemini) are time-stamped and will date fast. Signal density 4/5.
