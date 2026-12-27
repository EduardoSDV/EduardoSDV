# Eduardo Suarez Del Valle

Computer science junior at UMass Amherst, graduating in May 2028. I like working close to the hardware, and I'm looking for a Summer 2027 internship in systems, AI infrastructure or software engineering.

## Finished work

- **Lottery scheduler for xv6 (C).** I replaced the round-robin scheduler of a small teaching operating system with one that shares the processor by lottery tickets. Processes with 30, 20 and 10 tickets got 49.7%, 33.0% and 17.2% of the CPU, where 50%, 33.3% and 16.7% was expected. It was my part of a team course project, so I don't link the code here, but I'm happy to walk through it.
- **[AI models on a 4 GB laptop GPU](https://github.com/EduardoSDV/laptop-llm-benchmarks) (Python, llama.cpp, Ollama).** I measured how fast three language models run on my laptop and what slows them down. Loading the whole model onto the GPU made two 4B models 25% and 38% faster than Ollama's default.
- **[Interactive 3D portfolio](https://github.com/EduardoSDV/web-01-3d-portfolio) (Django, Three.js).** The home page is a 3D desk where you click objects to open each page.
- **[Notify](https://github.com/EduardoSDV/web-02-notify) (Flask, SQLAlchemy, SQLite).** A notes app with user accounts, where each user sees only their own notes. I started it in high school to take notes for every class.
- **[Resume site](https://github.com/EduardoSDV/cs-cv) (HTML, CSS, Bootstrap).** The code behind [my online resume](https://eduardosdv.github.io/cs-cv/).
- **Math Master (Django, SymPy, Plotly).** A website that solves equations, derivatives, integrals and limits, and draws graphs. *(Private)*

## Working on now

- **Connecticut River water safety (Python, scikit-learn, Jupyter).** Can rain predict when the river is too dirty to swim or row in? The model uses 1,935 water tests from 16 places. On 2025, a year it had never seen, it caught 15 of 18 unsafe tests, with false alarms on 43% of the safe ones. *(Private)*
- **NAREA, an offline AI assistant with memory (Python, Ollama, SQLite).** A Windows chat app that runs without internet and remembers only what you approve. I direct Claude Code to build it. It scored 18 of 20 on its own small memory test, against 4 of 20 with memory off. *(Private)*
- **Context engine (Python).** A tool to choose which code and documents a language model should read when space is limited. The first checks are done, and the engine isn't built yet. *(Private)*
- **Open source fixes (Python).** I'm preparing my first fix for [vLLM](https://github.com/vllm-project/vllm), a server for running language models. Nothing is submitted yet. *(Private)*
- **AI workstation on Linux (Python, Bash).** Scripts and benchmarks that turn Ubuntu into a machine for running AI models locally. Tested in WSL2 so far. *(Private)*

## Tools I made for myself

- **Development setup (PowerShell, Bash).** Installs my development tools on a new Windows or Linux computer, and skips what is already there. *(Private)*
- **Claude Code setup (Python).** My rules, agents, hooks and skills for Claude Code, with an installer. *(Private)*

The code for projects marked *private* isn't public yet, but I'm happy to walk through any of them.

**More:** [my resume](https://eduardosdv.github.io/cs-cv/)
