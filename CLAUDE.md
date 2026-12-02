# Animoo: rules for every session

Read `README.md` and `docs/STATUS.md` before starting.

- Work on one change at a time; commits go straight to `main` in small steps.
- Nemotron is the only LLM in the product (via `server/llm.py`: OpenCode free tier now, NVIDIA API later). The
  track requires it.
- Generated assets are cached in `library/` with their prompt, so a demo
  never depends on the GPU being up.
- The GPU box (Brev A100, $1.66/hr, from the $60 credit) bills until it is deleted. Delete it after
  the demo.
- Secrets stay in `.env` only.
- To verify a change, run it, look at it with a screenshot, and read the
  console. Then report what was actually checked.
