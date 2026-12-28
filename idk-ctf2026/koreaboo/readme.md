# [OSINT] koreaboo — Dizzer-mif-fix

**Category:** OSINT  
**Difficulty:** 150 pts  
**Author:** VelTa  
**Tools:** Web search, YouTube

## Challenge
We were given a three-line prompt with no attached files:
> "I've recently been so obsessed with the sound of their whistle.. I really hope I don't get arrested... Maybe I'll queue that game they played with them next round?"

Flag format: `idk{gamename_groupname}`.

## What I tried
At first, I jumped to the obvious red herring: **BLACKPINK** (*Whistle*) + **PUBG Mobile** (their 2020 *FUN MATCH* event), guessing `idk{pubgmobile_blackpink}`. That matched lines 1 and 3, but it completely ignored the most specific clue — getting arrested. Once I stopped forcing the BLACKPINK fit and treated the title **koreaboo** as a literal reference to **koreaboo.com**, the actual clues lined up.

## Solution
1. **The title (`koreaboo`) + Whistle + Arrest -> ILLIT**
   - ILLIT's fifth mini album *BREAK EVEN* (October 2026) features the title track **"You're Under Arrest" (체포하겠어)**, built around an addictive whistle hook and a pre-release whistle rhythm game called *Break Whistle*.
   - Koreaboo published articles covering both the stylized police uniform concept and the pre-chorus lyrics referencing the Miranda warning (*"Read him his rights, I got a lot of questions"* / *"Call Miranda, I've got a lot to ask"*).
2. **The game (`queue` + `next round`) -> League of Legends**
   - On *SUPER ILLIT* Episode 14 (**"LITgue of Legends"**), the members go to a PC bang and play a match against five elementary school kids (with Minju famously carrying 47/1/2 on Katarina).
   - The episode also features *Goose Goose Duck* near the end, making `idk{goosegooseduck_illit}` a close runner-up, but the matchmaking verb **"queue"** and **"next round"** clearly point to **League of Legends**.
3. **Formatting the flag**
   - Game: `leagueoflegends`
   - Group: `illit`

## Why it worked
Each line narrowed down one piece of the puzzle: the title pointed directly to Koreaboo's coverage, the whistle + arrest clue eliminated BLACKPINK in favor of ILLIT's *"You're Under Arrest"*, and *"queue"* distinguished League of Legends from *Goose Goose Duck* in the same variety show episode.

## Flag
`idk{leagueoflegends_illit}`
