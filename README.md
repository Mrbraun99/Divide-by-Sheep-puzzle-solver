# Divide by Sheep Puzzle Solver <sup>[Live Demo](https://mrbraun99.github.io/Divide-by-Sheep-puzzle-solver/)</sup>

Puzzle solver for the game Divide by Sheep supporting all 150 built-in levels across 5 worlds as well as custom JSON maps. You can browse levels, view solve-time benchmarks for harder stages, and step through each move of the computed solution.

<img src="assets/gif/main.gif" alt="Divide by Sheep solver demo" width="480" />

<table>
  <tr><td><strong>Domain</strong></td><td>Puzzle Solving, Game Simulation</td></tr>
  <tr><td><strong>Algorithm</strong></td><td>Prioritized BFS, Dead-End Pruning, State Deduplication</td></tr>
  <tr><td><strong>Data Structures</strong></td><td>Bucketed Priority Queue, String-Encoded Grid</td></tr>
  <tr><td><strong>Stack</strong></td><td>Vanilla JS, p5.js, Chart.js</td></tr>
</table>

### ⚙️ How It Works

1. **Compact State Encoding:** Each island packs its entity counts into a `6`-digit string so entire board states can be cloned and hashed cheaply.
2. **Bucketed Priority Search:** Each move simulates island capacities, laser walls, portals, bounce splits, TNT, wolves, and switches, sorting resulting states into three queues by remaining boat deliveries so the solver finishes deliveries sooner.
3. **Dead-End Pruning & Deduplication:** Unsolvable states are discarded immediately when surviving entities fall below boat requirements or explosions isolate the delivery island, while caching visited states prevents revisiting identical boards.
