The player acts as an engineer running a Mars station and must survive 15 days until a rescue team arrives.

Purpose

The program practices core C concepts through a game: user input and output, do-while and for loops, switch-case, if/else logic, functions, and random number generation with rand() and srand().

How it works

Difficulty selection: The player chooses Easy, Normal or Hard, which sets starting water, spare parts, module damage and sandstorm length.
Resources: The player manages health, energy, oxygen, water, spare parts and module damage.
Commands: Each turn the player picks an action:
explore for water and spare parts (risky)
produce oxygen from water
repair the module
check status
sleep to recover
simulate a sandstorm
seal the airlock by guessing a password
quit
Time and randomness: Every 3 valid turns a new day starts and oxygen drops. Many outcomes depend on random dice rolls compared against a threshold.
Ending: The game ends when health or oxygen reaches zero (loss), or when the player survives 15 days (win). A final report shows days survived, turns played, final stats and a score.
