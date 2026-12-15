---
tags:
  - mechanic
  - metamechanic
  - core
aliases:
  - Serial Actions
connections:
  - "[[mechanic_complex_actions|Complex Actions]]"
description: Distinct actions in quick succession
---
# `= this.file.aliases[0]`
> `= this.description`.

When performing a complex action that requires a series of tasks in quick succesion, a player must:
1. Identify the list of [[mechanic_skills|Skills]] involved (and their order); and the [[mechanic_difficulty|Difficulty]] of the [[mechanic_rollResolution|Roll]].
2. [[mechanic_rollResolution|Roll]] once.
3. Parse the result of the [[mechanic_rollResolution|Roll]] as normal, comparing agains the [[mechanic_difficulty|Difficulty]].
4. Take away the highest die, leave all others unchanged.
5. Parse the new result as if it was a new [[mechanic_rollResolution|Roll]] (same [[mechanic_difficulty|Difficulty]]).
6. [ ] Repeat steps 4 & 5 for however many actions the PC performs in quick succession

> Note: This complex action doesn't make a lot of sense from an NPC's side. Therefore, this page is formulated only from a player's POV.