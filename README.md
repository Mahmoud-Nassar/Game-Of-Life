# Parallel Game of Life

Conway's Game of Life in C++11, computed in parallel with POSIX threads.

## How it works
- The board is split by rows into tiles.
- Worker threads take tiles from a thread-safe producer-consumer queue (`PCQueue.hpp`).
- A mutex and condition variable make all tiles of a generation finish before the next one starts.
- The time of every tile and generation is recorded.
- The number of threads is limited to the number of rows.

`Semaphore.hpp` holds a counting semaphore wrapper; the engine does not currently use it.

## Input
A text file with one row per line and cells separated by spaces (1 = alive, 0 = dead):

```
0 1 0
0 1 0
0 1 0
```

## Usage
```cpp
#include "Game.hpp"

int main() {
    // generations, threads, board file, interactive, print
    Game game({10, 4, "board.txt", false, true});
    game.run();
}
```
Save this as `main.cpp`, then:
```bash
g++ -std=c++11 -pthread main.cpp Game.cpp utils.cpp -o game_of_life
./game_of_life
```

## Background
Operating Systems course project at the Technion.
