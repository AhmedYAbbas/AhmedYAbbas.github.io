---
title: 'TetrisClone-Timefall'
description: "A complete, guideline-accurate Tetris written in C# on top of my own engine to prove its scripting layer."
featured: true
date: "2026-08-04"
weight: 2
cover: 
    image: Images/tetris_clone_timefall.jpg
    alt: 'TetrisClone-Timefall'
    caption: 'TetrisClone-Timefall'
tags: ["C#", "Timefall"]
categories: [Programming, Game Engines]
---


A guideline-inspired Tetris implementation built in C# on top of [Timefall](/projects/timefall/) — built as a full, non-trivial game to test the scripting layer end to end. Every gameplay system (piece spawning, movement, rotation, line clears, scoring) is pure C# scripting against the engine's entity API. The rule during development: if a feature needed a new engine capability, it had to land as a generic, reusable engine system, never a Tetris-specific workaround. In the end the game needed no engine changes at all.

Implements the real ruleset: 7-bag randomizer, SRS rotation with wall/floor kicks, DAS/ARR movement tuning, lock delay, hold piece, a 5-piece next queue, ghost piece, and level-scaling gravity.

{{< loopvideo src="/Images/tetris_clone_timefall" poster="/Images/tetris_clone_timefall.jpg" caption="Gameplay: every rule here is C# script running on Timefall." >}}

***

[GitHub →](https://github.com/AhmedYAbbas/TetrisClone-Timefall)
