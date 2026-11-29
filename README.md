# The Last Train - Programming Fundamentals Project (Procedural / No Structs)

CS-1002: Programming Fundamentals (AI & DS)

## Architecture Overview
This project strictly follows primitive procedural programming concepts:
- **No Structs / No OOP**: All variables, game statuses, inventory, and building rooms are stored in primitive types (`int`, `char`, `bool`) and multi-dimensional parallel arrays.
- `include/`: Modular C++ header definitions (`config.h`, `state.h`, `level.h`, `simulator.h`, `physics.h`, `switches.h`, `logger.h`, `util.h`, `viewer_iface.h`).
- `src/core/`: Modular implementation files.
- `data/`: Building map (`building.txt`) and configuration (`initial-state.txt`).
- `out/`: Runtime save states (`savegame.txt`) and session summary reports (`game_summary.txt`).
- `docs/`: Architecture diagram (`Project_Diagram.jpg`), flowchart (`Flowchart.png`) and game screenshot (`ConsoleUI.png`).

## Build Instructions (g++ C++17)
```bash
g++ -std=c++17 -Wall -Wextra -Iinclude src/core/*.cpp -o last_train
./last_train
```
## How to Play
Run the commands from the project folder (the game reads `data/` and writes to `out/` using relative paths).

```bash
./last_train
```

Enter a starting floor (1-5) and room (1-4). Then type one command at a time:
- `move` (then target floor and room), `inspect`, `collect` (then the item symbol, e.g. `<`), `use` (then the item symbol), `unlock` (then the code), `board`
- `save`, `load`, `map`, `status`, `quit`

The game ends in victory when you board the train at F5-R2 with the Train Key, the passenger rescued, the cat secured and Lift 2 repaired. It ends in defeat if Energy or Time reaches 0. A winning run is only possible from some starting rooms (for example F4-R1).

## Run the Sample (winning) Game
`data/sample_input.txt` holds a full winning sequence starting at F4-R1:

```bash
mkdir -p out
./last_train < data/sample_input.txt
```

The game finishes with `TRAIN BOARDED! MISSION COMPLETED!` and Final Score 520. It writes `out/savegame.txt` and `out/game_summary.txt`.

## Verify Deterministic Output
Run the same input twice and compare everything. No output from `cmp` means the files are identical.

```bash
./last_train < data/sample_input.txt > /tmp/run1.txt
cp out/game_summary.txt /tmp/summary1.txt
cp out/savegame.txt /tmp/save1.txt
./last_train < data/sample_input.txt > /tmp/run2.txt
cmp /tmp/run1.txt /tmp/run2.txt && cmp /tmp/summary1.txt out/game_summary.txt && cmp /tmp/save1.txt out/savegame.txt && echo "Identical output"
```

If it prints `Identical output`, the screen output, the summary and the save file match across runs.