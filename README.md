I'm a data scientist, currently Head of AI at [Beamery](https://beamery.com), founder of [Perfogram](https://perfogram.ai), and a researcher in Computer Vision, lifelogging and AI.

- **AI leadership:** I lead the AI function at Beamery, turning job data into practical tools for talent and workforce planning.
- **Research:** At Dublin City University I worked on lifelogging systems and co-founded and organised the [NTCIR Lifelog evaluation benchmark](https://lifelogsearch.org/). Earlier, in Grenoble, I worked on automatic image annotation and visual concept detection.

## Personal projects

### Agent skills

<a href="https://github.com/ramialbatal/mapper-builder"><img src="images/mapper-builder.svg" width="180" align="left" hspace="12" alt="mapper-builder: any text in, the matching entry of your list out"></a>

[mapper-builder](https://github.com/ramialbatal/mapper-builder) is an agent skill that standardises messy data fields before you count or analyse them. It builds mappers: each takes a messy text, such as `"sr. sw eng"` or a receipt line, and returns the matching entry of your list or hierarchy (O*NET, ESCO, ICD-10 or your own categories).

<br clear="left">

- **How it works:** your agent asks five quick questions per field, prepares the list once, and saves the result as its own skill that any agent can reuse.
- **Local by default:** it runs on your computer, free, with no API key. Online models are optional.
- **Honest about accuracy:** every answer is labelled confident or unsure, and with about 50 checked examples it measures its own accuracy.
- **Any agent:** Claude Code, Codex, Cursor, Gemini CLI and others.

<br>

---

### Auto-research

<a href="https://github.com/ramialbatal/autozip"><img src="images/autozip.svg" width="180" align="left" hspace="12" alt="autozip: smaller zip files, found by AI agents"></a>

[autozip](https://github.com/ramialbatal/autozip) is a small lab that runs itself: AI agents run compression experiments one after another, overnight, to build a better zip encoder. Each round, an agent tries one idea. A fixed referee checks that every file still unzips byte for byte, times it and scores it. Better versions are kept, and the rest are undone and logged.

<br clear="left">

- **The goal:** zip files smaller than `zip -9` and Google's zopfli, in half of zopfli's time, that still open in any unzip tool.
- **So far:** from zip's own algorithm to 6% smaller than `zip -9` at the first milestone, with the strongest level already just ahead of zopfli on the practice files.
- **Built to be trusted:** a score fixed before round 1, hidden test files the agents never see, and AI-written code run only in throwaway sandboxes.

<br>

---

### Live clocks

<a href="https://ramialbatal.github.io/"><img src="images/clocks.svg" width="180" align="left" hspace="12" alt="live clocks: the world's big questions, second by second"></a>

Five clocks, each answering one big question in plain words, second by second, from the latest official data: how hot the world is getting, whether emissions are falling, how fast renewable power is growing, what the world spends on armies, and whether jobs are keeping up.

<br clear="left">

- **The clocks:** [Warming](https://ramialbatal.github.io/warming-clock/) · [Emissions](https://ramialbatal.github.io/emissions-clock/) · [Renewables](https://ramialbatal.github.io/renewables-clock/) · [Peace](https://ramialbatal.github.io/peace-clock/) · [Jobs](https://ramialbatal.github.io/jobs-clock/)
- **For everyone:** in English, French, Spanish and Arabic, and free to embed on any website.
- **Open source:** all five are built on [clock-core](https://github.com/ramialbatal/clock-core), a shared toolkit with notes on how they're built and how to add a new one.

<br>

## Find me

[Website](https://ramialbatal.github.io) · [LinkedIn](https://www.linkedin.com/in/ramialbatal) · [Google Scholar](https://scholar.google.com/citations?user=tuG6AlQAAAAJ)
