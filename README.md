# Random Walk

A Java console simulation of the classic "drunken cockroach" random walk problem. A cockroach starts in the middle of an `n × m` room and moves to a random neighboring tile (one of eight directions) until it has visited every tile, or until 50,000 steps have been tried.

## Output

- The total number of legal moves, if every tile was visited
- A density map showing how many times each tile was visited

Example for a 4 × 4 room:

```
Enter room's row: 4
Enter room's column: 4
Total number of legal moves that cockroach made: 84
Density of the walk:
4 9 7 3
4 11 10 5
3 6 10 5
1 1 3 3
```

The numbers change on every run.

## Running

```bash
cd randomWalk
javac -d out src/*.java
java -cp out Main
```

Requires JDK 16 or later (the code uses pattern matching for `instanceof`).

## Project structure

```
randomWalk/src/
├── Main.java       # Room setup, the walk and the output
└── Position.java   # A row and column position
```
