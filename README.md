I'm a data scientist, currently Head of AI at [Beamery](https://beamery.com), founder of [Perfogram](https://perfogram.ai), and a researcher in Computer Vision, lifelogging and AI.

- **AI leadership:** I lead the AI function at Beamery, turning job data into practical tools for talent and workforce planning.
- **Research:** At Dublin City University I worked on lifelogging systems and co-founded and organised the [NTCIR Lifelog evaluation benchmark](https://lifelogsearch.org/). Earlier, in Grenoble, I worked on automatic image annotation and visual concept detection.

### Personal projects

Open-source projects where I explore what data and AI can do, from live clocks on the world's big questions to AI agents that run their own research. Everything is open, documented and open to contributions.

#### Live clocks

Each clock answers one big question in plain words, second by second, from the latest official data. All are in English, French, Spanish and Arabic, and free to embed on any website.

| Clock | The question it answers | |
|---|---|---|
| <img src="https://ramialbatal.github.io/warming-clock/img/icon.svg" width="22" height="22" alt="" align="center"> [Warming](https://ramialbatal.github.io/warming-clock/) | How much hotter is the world, and how close are we to the 1.5°C limit? | [code](https://github.com/ramialbatal/warming-clock) |
| <img src="https://ramialbatal.github.io/emissions-clock/img/icon.svg" width="22" height="22" alt="" align="center"> [Emissions](https://ramialbatal.github.io/emissions-clock/) | Are CO₂ and methane emissions falling fast enough? | [code](https://github.com/ramialbatal/emissions-clock) |
| <img src="https://ramialbatal.github.io/renewables-clock/img/icon.svg" width="22" height="22" alt="" align="center"> [Renewables](https://ramialbatal.github.io/renewables-clock/) | Is the world on track to triple renewable power by 2030? | [code](https://github.com/ramialbatal/renewables-clock) |
| <img src="https://ramialbatal.github.io/peace-clock/img/icon.svg" width="22" height="22" alt="" align="center"> [Peace](https://ramialbatal.github.io/peace-clock/) | Is the world spending more on armies, and at what human cost? | [code](https://github.com/ramialbatal/peace-clock) |
| <img src="https://ramialbatal.github.io/jobs-clock/img/icon.svg" width="22" height="22" alt="" align="center"> [Jobs](https://ramialbatal.github.io/jobs-clock/) | Is job growth keeping up with the people looking for work? | [code](https://github.com/ramialbatal/jobs-clock) |

All five share [clock-core](https://github.com/ramialbatal/clock-core), an open toolkit with notes on how they're built and how to add a new one.

#### Auto-research

<a href="https://github.com/ramialbatal/autozip"><img src="https://raw.githubusercontent.com/ramialbatal/autozip/main/docs/banner.svg" width="420" alt="autozip: smaller zip files, found by AI agents"></a>

[autozip](https://github.com/ramialbatal/autozip) is a small lab that runs itself: AI agents run compression experiments one after another, overnight, to build a better zip encoder. Each round, an agent tries one idea. A fixed referee checks that every file still unzips byte for byte, times it and scores it. Better versions are kept, and the rest are undone and logged.

- **The goal:** zip files smaller than `zip -9` and Google's zopfli, in half of zopfli's time, that still open in any unzip tool.
- **So far:** from zip's own algorithm to 6% smaller than `zip -9` at the first milestone, with the strongest level already just ahead of zopfli on the practice files.
- **Built to be trusted:** a score fixed before round 1, hidden test files the agents never see, and AI-written code run only in throwaway sandboxes.

### Find me

[Website](https://ramialbatal.github.io) · [LinkedIn](https://www.linkedin.com/in/ramialbatal) · [Google Scholar](https://scholar.google.com/citations?user=tuG6AlQAAAAJ)
