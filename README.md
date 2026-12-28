![logo](/docs/img/logo.png)

## Hi fellows 👋

I'm Andreas, a developer, consultant and trainer from Austria, focused on **IBM i** and **Linux**.
Most of my open source work is about bringing modern DevOps to IBM i: build, deploy and the tooling around it.

🏅 IBM Champion 2023 – 2026 · 🎤 Speaker at COMMON Europe

🌐 [prouza.at](https://prouza.at/): training, consulting & projects  
💬 [Blog](https://github.com/andreas-prouza/blog/issues): technology discussions

---

### 🚀 My projects

#### [OBI: Object Builder for i (VS Code extension)](https://marketplace.visualstudio.com/items?itemName=andreas-prouza.obi)

Build IBM i objects from sources you keep locally and in git.
OBI detects what changed, rebuilds everything that depends on it in the right order and brings joblogs, spool files and compile errors back into VS Code.
Build history, build packages, a dependency graph and tools for AI assistants are included.  
➡️ [obi-extension](https://github.com/andreas-prouza/obi-extension) · [OBI backend](https://github.com/andreas-prouza/obi) (Python, runs on IBM i)

![OBI build summary](https://github.com/andreas-prouza/obi-extension/raw/HEAD/asserts/img/ext/build-summary.png)

#### [i-Releaser](https://github.com/andreas-prouza/i-releaser)

Deployment workflows for IBM i.
Define the stages of a release (build, test, production, ...) and what happens in each of them, then run them from the web app or the Web API, with a log of every step and who started it.
Also includes parallel branches, DB deployment of large tables with minimal downtime, Jira integration and an MCP server for AI agents.

![i-Releaser](https://github.com/andreas-prouza/i-releaser/raw/HEAD/docs/img/deployment.png)

#### [i-debugger (VS Code extension)](https://marketplace.visualstudio.com/items?itemName=andreas-prouza.i-debugger)

Debugger for IBM i in VS Code, over the SSH connection of Code for IBM i. The IBM i Debug Service, its certificates and ports are not needed.
Debug batch jobs, 5250 sessions, jobs waiting for an answer to a message and web services (service entry points).
It has breakpoints with conditions, log points and watches that stop when a variable changes, and works without a local source.
Works with ILE RPG, CL, COBOL, C, C++, embedded SQL, SQL procedures and OPM programs. *Status: preview*  
➡️ [i-debugger](https://github.com/andreas-prouza/i-debugger)

![i-debugger: a program stopped at a breakpoint](https://github.com/andreas-prouza/i-debugger/raw/HEAD/images/screenshots/debug.png)

#### More

* [ibm-i-build-obi](https://github.com/andreas-prouza/ibm-i-build-obi): use OBI without VS Code (RDi, other IDEs, scripts), with an example project
* [ibm-i-build](https://github.com/andreas-prouza/ibm-i-build): example project with VS Code, git and GNU Make
* [python-webapi](https://github.com/andreas-prouza/python-webapi): Python Web API with the IBM i database

#### Contributions

I also contribute to other IBM i projects, such as
[Code for IBM i](https://github.com/codefori/vscode-ibmi),
[Db2 for IBM i](https://github.com/codefori/vscode-db2i) and
[DSPF Designer](https://github.com/Balrocj/dspf-designer).

---

### 🎯 My focus

* **DevOps on IBM i**: automation and connecting the steps develop → build → test → deploy
* **Database**: Db2 for i, performance analysis and optimisation
* **ILE RPG, CL, SQL** and the ILE concept (service programs, binding, ...)
* Global exception handling in RPG and SQL
* **Open source on IBM i**: Python, PASE, microservices and web services (client & server)
* TCP socket communication and analysis, down to the packet level
* SSL/TLS: certificates, encryption, ciphers
* **AI meets IBM i**: MCP servers and AI assistants for IBM i tooling
* **Linux**: I switched completely from Windows to Linux and love it
* **Python** 🫶, also PHP, Java and TypeScript
