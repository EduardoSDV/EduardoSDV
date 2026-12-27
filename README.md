# Eduardo Suarez Del Valle

Computer science junior at UMass Amherst, graduating in May 2028. I like the layer between hardware and applications: schedulers, memory, and getting models to run on small machines. I'm looking for a Summer 2027 internship in software, systems, AI infrastructure or security.

## Selected work

**Lottery scheduler for xv6** · C, RISC-V, QEMU<br>
My part of a three-person operating systems project. It replaces round-robin scheduling in a teaching kernel with one that shares the processor by lottery tickets. Processes with 30, 20 and 10 tickets got 49.7%, 33.0% and 17.2% of the CPU, where 50%, 33.3% and 16.7% was the target. It's coursework, so I don't link the code, but I'm happy to walk through it.

**[Language models on a 4 GB laptop GPU](https://github.com/EduardoSDV/laptop-llm-benchmarks)** · Python, llama.cpp, Ollama<br>
What limits local models on ordinary hardware. Ollama kept a third of two 4B models off the GPU by default, and loading them fully made them 38% and 25% faster. A 35B model fell from 21 to 12 tokens per second as the laptop heated up.

**[Student dropout early warning](https://github.com/EduardoSDV/student-dropout-early-warning)** · Python, pandas, scikit-learn<br>
How early can a college spot students who may drop out? With room to contact one student in five, a model reaches 38% of future dropouts at enrolment and a simple rule reaches 30%. After one semester, counting units passed works almost as well. [Read the report](https://eduardosdv.github.io/student-dropout-early-warning/).

**[Club Calendar for Canvas](https://github.com/EduardoSDV/canvas-club-calendar)** · JavaScript, Chrome Extensions<br>
Shows club events on the Canvas dashboard and adds them to your calendar. A new version of a project a friend and I made at HackUMass 2026.

**[Notify](https://github.com/EduardoSDV/web-02-notify)** · Python, Flask, SQLAlchemy, SQLite<br>
A notes app I started in high school. Notes are private to each account, and the tests check things like one user trying to reach another's note.

**[Math Master](https://github.com/EduardoSDV/math-master)** · Python, Django, SymPy, Plotly<br>
Solves equations, calculus and limits, and draws graphs. Typed math goes through a parser that never runs it as code, and the tests try to break that.

**[Interactive 3D portfolio](https://github.com/EduardoSDV/web-01-3d-portfolio)** · Django, Three.js<br>
A site you navigate by clicking objects on a 3D desk. It also works with a keyboard or without 3D.

## In progress

These repositories are private for now.

- **River water safety** (Python, scikit-learn): predicts unsafe bacteria levels in the Connecticut River from rainfall. On 2025, a year held back until the end, it caught 15 of 18 unsafe samples. A simpler baseline caught 13, so the lead is small.
- **NAREA** (Python, Rust, SQLite): an offline assistant for Windows that remembers only what you approve.
- **Context engine** (Python, SQLite): picks which code a language model should read, and corrects its earlier answers when that code changes.

## More

[Resume](https://eduardosdv.github.io/cs-cv/) · Spanish, English and French · Rowing at UMass
