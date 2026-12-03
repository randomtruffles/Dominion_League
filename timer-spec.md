---
title: League Timer Specification
layout: rules_faq
date: 2026-12-03
---
The League Table setting uses a timer, called "Adaptive" in the Dominion Online client, to promote a reasonable pace of play. Currently, it has the following specification:

- You start your first turn with 4 minutes on their timer.

- When you are prompted to make a decision, you are given 4 seconds of free decision time to make the decision before your timer is impacted.
   - When you become the active player (for example, at the start of your turn, or during another player's turn), you are given double this free decision time.

- At the end of each turn, your timer will increment 4 seconds times the maximum number of decisions you made on any of your 3 previous turns.
   - Your timer will be set to a minimum of 10 seconds if it would otherwise be below that at this time.
   - Your timer cannot exceed 4 minutes at any time.
   - For example, if you made 10, 15, and 8 decisions in your past three turns, you will have 60 seconds (4 seconds * 15 decisions) added to your timer.

- If you run out of time, your turn will end automatically.
   - If necessary, the game will resolve certain actions by default, such as declining to exchange any Travellers.
   - You can manually trigger this using the "Force End Turn" button to preserve time on your clock for future turns. By default, this button appears only when your time is low. You can adjust when it appears in the settings (using the gear icon in-game or in the lobby).

- The timer pauses when you request an undo. This is to allow discussion of the undo should there be any dispute without worrying about running out of time.