# Hi, I'm Mert

Student at İstinye University. I build agent systems, local-first apps and applied ML projects, and I measure whether they work.

## Featured

**[leonida-shorts-factory](https://github.com/MertTomak/leonida-shorts-factory)**: a multi-agent content pipeline on Claude Code.
- Eight subagents research, plan, write, render, package and review short videos, and a human approves every piece before it's published.
- The review loop is capped at two fix rounds.
- A live "Agents Office" dashboard is fed by Claude Code hooks.
- Remotion templates render the videos, and CI renders them with layout checks.
- *TypeScript · Remotion · React Three Fiber · Claude Code*

**[leonida-knowledge-base](https://github.com/MertTomak/leonida-knowledge-base)**: the pipeline's memory, a source-grounded RAG knowledge base.
- Verdicts are computed from the sources, not chosen by an agent.
- Search is hybrid (BM25 plus local embeddings), and it answers "I don't know" when nothing in the base is close enough.
- An MCP server gives the agents search and write tools.
- CI fails if eval results drop below the baseline.
- *TypeScript · SQLite FTS5 · transformers.js · MCP*

**[phantom-api](https://github.com/MertTomak/phantom-api)**: finds calls to library APIs that don't exist in Python code, the kind LLMs invent.
- It reads code or a markdown answer without running it and suggests the real name (`np.linalg.mean` → `numpy.mean`).
- The standard library is checked at runtime, and NumPy, pandas, Matplotlib, PyTorch, scikit-learn and SciPy against their documentation indexes.
- On a held-out set of real code it raised 1 false alarm in 242 API references. It caught 87% of 53 LLM-style hallucinations.
- CLI and MCP server, no dependencies, and CI blocks changes that make it noisier or blinder.
- *Python · ast · MCP*

**[tavern-dashboard](https://github.com/MertTomak/tavern-dashboard)**: a local-first Hearthstone stats app for the Mac ([live demo](https://tavern-dashboard.vercel.app)).
- It records games from the game's own log files and shows archetype-level matchups.
- Insights are written in plain sentences and stay quiet when there isn't enough data.
- It includes an in-game deck tracker.
- *Next.js · SQLite · Electron*

**[CAR-QMS](https://github.com/MertTomak/CAR-QMS)**: a multi-branch automotive quality management system.
- Failed checks open nonconformity tickets tagged with the ISO clauses they violate.
- A deterministic conformity engine reports gaps between procedures and standards.
- *Angular · ASP.NET Core 8 · EF Core · SQL Server*

## More projects

- **[Aralas](https://github.com/MertTomak/aralas)**: speech recognition for spontaneous Kazakh with Kazakh-Russian code-switching. It compares published, from-scratch and fine-tuned models by WER. *Python*
- **[GrammarLens](https://github.com/MertTomak/GrammarLens)**: grammatical error-type classification on a self-built dataset, from Naive Bayes to DeBERTa-v3 (macro-F1 0.952). A team project for an NLP course. *Python*
- **[CampusSlot](https://github.com/MertTomak/SWE307-Term)**: classroom and equipment reservations with QR check-in and automatic no-show release. *React · Express · PostgreSQL · Prisma*

## Tools I use most

TypeScript, Python, C#, C++, React and Next.js, Node.js, SQL (SQLite, PostgreSQL, SQL Server), PyTorch and Hugging Face, Claude Code (subagents, skills, hooks, MCP), GitHub Actions.
