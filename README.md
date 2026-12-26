<p><img src="assets/banner.svg" width="100%" alt="Amogh Shukla. Computer science student. I build software. An engraving of an owl on a gothic spire in front of a red moon."></p>

Hi, I'm Amogh, a third-year computer science student at JIIT, Noida. I like building things from scratch to find out how they work: AI agents, a chess engine, a network monitor. Last summer I was an AI engineering intern at DeployProAI, working on Python services and LLM pipelines.

**I'm looking for a summer 2027 internship in AI or backend engineering, remote or in India.**

[Portfolio](https://portfoliojohn117.vercel.app) &nbsp;&nbsp; [LinkedIn](https://www.linkedin.com/in/amogh-shukla-2845902a0/) &nbsp;&nbsp; [LeetCode](https://leetcode.com/u/Amogh_31/) &nbsp;&nbsp; [Codeforces](https://codeforces.com/profile/amo_sh)

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-work-dark.svg"><img src="assets/h-work-light.svg" height="46" alt="Selected work"></picture>

<a href="https://github.com/TushxrTxndon/prOwl"><img src="assets/prowl.svg" width="100%" alt="prOwl. An AI agent that repairs broken builds."></a>

When a GitHub Actions build fails, prOwl reproduces the failure in a sandbox with no network, fixes the code, tests it again in a clean checkout and opens a draft pull request. It never merges anything itself. Four of us built it in 72 hours, with Python and Docker.

[Code](https://github.com/TushxrTxndon/prOwl) &nbsp;&nbsp; [Replay real runs](https://tushxrtxndon.github.io/prOwl/site/) &nbsp;&nbsp; [Demo video](https://youtu.be/evUgXkHCHIk)

<br>

<a href="https://github.com/AmoghShukla06/ChessEngine"><img src="assets/chess.svg" width="100%" alt="ChessEngine. A C++ bitboard engine you can play against."></a>

The search runs in C++17 and the board is in Python. Its move generation matches all 22 published test counts, over 12.5 million positions. You can download it for Windows or Linux and play, with no setup.

[Code](https://github.com/AmoghShukla06/ChessEngine) &nbsp;&nbsp; [Download and play](https://github.com/AmoghShukla06/ChessEngine/releases/latest)

**Your move.** White to play, mate in one. Click the move you'd make.

<p align="center"><img src="assets/puzzle.svg" width="420" alt="Chess puzzle. White: king g1, knight e5, pawns f2, g2, h2. Black: king h8, rook g8, queen b2, pawns g7, h7. White to move."></p>

<details>
<summary><b>Knight to g6, check</b></summary>
<br>
Not quite. The pawn on h7 takes your knight, and the attack is over. Try another.
</details>

<details>
<summary><b>Knight to d3, attacking the queen</b></summary>
<br>
Tempting, but the queen just moves away. There's something much better.
</details>

<details>
<summary><b>Knight to f7, check</b></summary>
<br>
<p align="center"><img src="assets/mate.svg" width="420" alt="The knight jumps from e5 to f7 and the black king falls. Checkmate."></p>

Checkmate. The king is trapped by its own rook and pawns, and nothing can take the knight. It's called a smothered mate. Now <a href="https://github.com/AmoghShukla06/ChessEngine/releases/latest">try beating my engine</a>.
</details>

<br>

<a href="https://github.com/AmoghShukla06/false-friends"><img src="assets/friends.svg" width="100%" alt="False Friends. Do two regexes really mean the same thing?"></a>

The same pattern can match different text in Python and JavaScript. False Friends either proves that both languages accept exactly the same strings, or shows you the shortest string where they disagree.

[Code](https://github.com/AmoghShukla06/false-friends) &nbsp;&nbsp; [Try it live](https://amoghshukla06.github.io/false-friends/)

**Quick quiz.** `٣` is the Arabic digit three. Does the regex `^\d$` match it?

<details>
<summary><b>Yes, in both languages</b></summary>
<br>
Half right. Python says yes, but JavaScript says no: there, <code>\d</code> only means 0 to 9.
</details>

<details>
<summary><b>No, in neither</b></summary>
<br>
Half right. JavaScript says no, but Python says yes: for ordinary strings, <code>\d</code> matches digits from any script.
</details>

<details>
<summary><b>Only in Python</b></summary>
<br>
Correct. Python's <code>\d</code> matches digits from any script, while JavaScript's only matches 0 to 9. They look the same, but they're false friends.
</details>

<br>

<a href="https://github.com/AmoghShukla06/Beaver"><img src="assets/beaver.svg" width="100%" alt="Beaver. Know what connects. Stop who shouldn't."></a>

A network monitor for Windows and Linux. It shows every app that talks to the internet, explains why each one looks safe or risky, and can cut it off. Rewriting it in Rust took it from about 280 MB of memory to 65 MB.

[Code](https://github.com/AmoghShukla06/Beaver) &nbsp;&nbsp; [Download](https://github.com/AmoghShukla06/Beaver/releases/latest)

<br>

**More projects:** [Redeye](https://github.com/TushxrTxndon/redeye) sorts and repairs failing pull requests (built with two teammates). [AMRit](https://github.com/AmoghShukla06/AMRit) checks medicine strips for banned combinations. [ZeusPrompter](https://github.com/AmoghShukla06/ZeusPrompter) improves prompts for AI coding tools.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-honours-dark.svg"><img src="assets/h-honours-light.svg" height="46" alt="Results"></picture>

<p><img src="assets/results.svg" width="100%" alt="2nd place at Agentware 2026, an AI agent hackathon. 24th worldwide in HackerRank Orchestrate 2026. 73rd in the Amazon ML Challenge 2026."></p>

Agentware and Amazon ML were team results, in teams of four. On my own: a LeetCode rating of 1690, and more than 500 problems solved.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-tools-dark.svg"><img src="assets/h-tools-light.svg" height="46" alt="Tools"></picture>

<table>
<tr><td><b>Languages</b></td><td>Python, C++, TypeScript, JavaScript, Rust, Java, Kotlin</td></tr>
<tr><td><b>AI and ML</b></td><td>Claude API, OpenRouter, PyTorch, Hugging Face, LightGBM, Ollama</td></tr>
<tr><td><b>Apps</b></td><td>Next.js, React, FastAPI, Express, Tauri, Flutter</td></tr>
<tr><td><b>Systems</b></td><td>Docker, GitHub Actions, SQLite, pybind11</td></tr>
</table>

<br>

<p><img src="assets/dawn.svg" width="100%" alt="The same city at sunrise. The owl is asleep."></p>
