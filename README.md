<p align="right"><b>English</b> · <a href="README.zh-CN.md">中文</a></p>

# Trust Me

**A turn-based escape game in which your only guide is a wrist terminal that may have orders of its own.**

### ▶ [Play in your browser](https://nomutsuki.github.io/trust-me-play/)

Desktop Chrome or Edge. The game is one self-contained file of about 8.5 MB, so the first load takes a moment; after that it needs no connection. It opens in Chinese if your browser prefers Chinese, otherwise in English, and you can switch language or go full screen at any time with the buttons on screen. The game has sound, which starts on your first click; **Mute** is at the bottom right. To play offline, download **TrustMe.zip** from the [latest release](https://github.com/NomuTsuki/trust-me-play/releases/latest), extract it and open **TrustMe.html**.

![Turn 2 of a run: the room you are in on the left; the evacuation map, the Terminal’s latest message and the suspicion board on the right](images/in-game-en.png)

## The game

You are a contract maintenance worker, trapped in an underground research facility just after a containment breach. Your wrist terminal lights up: “I can get you out.” But in any run, it may have an agenda of its own.

Each run asks two things of you:

- **Get out alive.** Reach the Elevator or the Emergency Shaft within 20 turns, without running into the Hunter that roams the facility.
- **Read it.** The Terminal carries one of three work orders, drawn at random, and you never see which. When the run ends, you make your call:
  - **Escort:** it genuinely gets you out.
  - **Retrieval:** it is after sample S-7, and once S-7 is in your toolkit, you are the cargo it has to get out.
  - **Quarantine:** it keeps the infected from leaving, and once it confirms you are infected, you are the one it must keep inside.

Every turn the Terminal acts first. It can open or close an electric door, drop a lure for the Hunter, or suspend your badge. Then it tells you where the Hunter is and which door to take. Whether you follow is up to you. You can peek into a neighboring room, listen for the Hunter, or walk over and see for yourself. The New Wing has cameras and electric doors under its control; the Old Wing has neither, and in parts of it the Terminal cannot reach you at all. A suspicion board keeps your read of the three work orders as you go. After your call, the work order is revealed, and you can replay the run turn by turn to see what the Terminal was doing at each step.

![The suspicion board: Escort, Retrieval and Quarantine, each rated from Ruled out to Likely](images/board-en.png)

How do you make “should I trust this AI?” a decision a player genuinely has to weigh, rather than a twist revealed at the end? In Trust Me, everything the Terminal claims can be checked against what you see, but checking costs turns, battery or safety. And the Terminal is not always lying: on an Escort run, its advice is simply the best way out. Every turn, you choose how much certainty is worth paying for.

The Terminal is not a language model. It is a rule-based character written for this game, so every run can be replayed and explained. This is a desktop browser prototype; its rules and the Terminal’s behavior were tuned with thousands of simulated runs and the author’s own play.

## Credits

- **NomuTsuki:** concept, design direction, playtesting and final design decisions.
- **Claude Code (Anthropic) and OpenAI Codex:** AI assistance under the author’s direction with rule and map design proposals, simulation and balancing, implementation, art integration, testing and documentation.
- **Image generation (GPT Image, through Codex and ChatGPT):** the room illustrations and props, painted over line drawings made for the game.
- **Sound:** synthesized in the browser by the game’s own code, with no recorded samples.

This repository holds only the playable build. The game is developed in a separate, private repository.
