<img src="assets/terminal.svg" alt="Terminal: Amrita Sood, AI engineer and software developer. Every system I build has one part whose job is to say no." width="100%">

Hi, I'm Amrita. I build software with LLMs in it, and I don't trust the LLM. I spent a year of undergraduate research breaking RAG systems, so now I write the tests before the feature and publish the weak spots next to the good numbers.

I finished my Bachelor of Computer Information Systems at the University of the Fraser Valley in 2026. I live in Abbotsford, BC, and I'm looking for a software or AI engineering role in Canada.

**[Portfolio](https://portfolio-neon-nine-82.vercel.app)** · **[Build logs](https://amrita-blog.vercel.app)** · **[LinkedIn](https://www.linkedin.com/in/amritasood)**

## What I've built

| Project | What it does | Worth knowing |
| --- | --- | --- |
| **[PR Review Agent](https://github.com/amrita-122/pr_review)**<br>Python, FastAPI, LangGraph, Postgres | A GitHub App that reviews pull requests and treats every one as hostile. If a worker dies mid-review, another one picks the job up. | Security agent: 93.6% precision and 96.7% recall on 20 planted bugs |
| **[TieOut](https://github.com/amrita-122/tieout)**<br>Python, pgvector, Claude, React | Tells you what changed in a company's financial filing. Code does the math, never the model. *In progress.* | Correct answers went from 40% to 73% on 75 locked test questions |
| **[Bid Intake Assistant](https://github.com/amrita-122/bid-intake-assistant)**<br>Python, FastAPI, Power Automate | Reads a construction tender and checks that every fact is really on the page. [Try the walkthrough](https://bid-intake-assistant.vercel.app). *Prototype.* | 73 of 73 quotes found in a real 86-page tender, plus 2 mistakes in the tender itself |
| **[ParkSmart](https://github.com/amrita-122/parksmart)**<br>React, Node, MongoDB, Socket.IO | Find, book and pay for a parking spot on a live map. [Open the demo](https://parksmart-zeta.vercel.app). | One conditional database write claims a spot, so two people can't book it |
| **[RAG Red Team](https://github.com/amrita-122/rag)**<br>Python, LangChain, Chroma | My research code. It attacks chatbots with prompt injection, data leaks and poisoned documents, then scores what gets through. | 70 labelled attacks against two targets. The paper is being written |
| **[Site Pulse](https://github.com/amrita-122/site-pulse)**<br>PHP, WordPress | Watches versions, updates, debug mode and HTTPS on WordPress sites, and emails you when something new breaks. | Has a REST API with a read-only role, so one tool can poll many sites |

## Things I got wrong

- I expected reranking to be the big win in TieOut. It found fewer of the right pages, so I cut it.
- One test run said my new review agent had wrecked precision. The bug was in my scoring: I had counted correct findings as false alarms.
- In my research, an agent looked like it had zero leaks. It was timing out.

## Tools I use most

**AI:** Claude API, LangGraph, LangChain, RAG, evals, red teaming, MCP<br>
**Backend:** Python, FastAPI, Django, Node.js, Express, PostgreSQL, MongoDB<br>
**Frontend:** React, TypeScript, Tailwind CSS<br>
**Shipping:** Docker, GitHub Actions, AWS, Terraform, Linux
