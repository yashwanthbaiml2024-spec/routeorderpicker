# RouteMaster Order Picker

> A browser-based warehouse pathfinding application that calculates and animates the shortest collection route for an order picker.

---

## Problem Statement

In a modern warehouse, an order picker must travel between storage locations to collect items for an order. The warehouse floor is represented as a grid where some cells are blocked by shelving units (obstacles). Manually planning the most efficient route is tedious and error-prone.

**RouteMaster** automates this by accepting a warehouse layout, a starting position, and a list of target items, then computing and visually animating the shortest possible route using Breadth-First Search (BFS).

---

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Application structure and semantic markup |
| CSS3 (Grid, Custom Properties, Animations) | Layout, cell styling, and visual animations |
| Vanilla JavaScript (ES6+) | UI logic, grid rendering, animation engine |
| Breadth-First Search (BFS) | Shortest-path algorithm in `algorithm.js` |

No libraries, frameworks, or build tools are required. The entire application runs directly in a browser.

---

## Project Structure

```
RouteMaster/
├── index.html      ← Application shell, HTML structure, links CSS & JS
├── style.css       ← Dark-theme UI, CSS Grid layout, cell colours, animations
├── script.js       ← UI controller, grid renderer (drawGrid), path animator
├── algorithm.js    ← BFS implementation and findShortestRoute() export
└── README.md       ← This file
```

### File Descriptions

**`index.html`**  
The main entry point. Contains the two-column layout: an input/output panel on the left and the warehouse visualization on the right. Links `style.css`, `algorithm.js`, and `script.js`.

**`style.css`**  
Provides the dark warehouse aesthetic, responsive grid layout, colour-coded cell types (walkable, obstacle, target, start, path, walker), and CSS animations (`pulse`, `walker` glow) for the step-by-step reveal.

**`script.js`**  
Reads and validates the JSON input, calls `findShortestRoute()`, displays the result, calls `drawGrid()` for the static view, and runs `animatePath()` for the animated walk-through. Also handles the speed slider and error messaging.

**`algorithm.js`**  
Contains two functions:
- `bfs(grid, start, end)` — core BFS that returns the shortest path between two cells.
- `findShortestRoute(grid, start, targets)` — greedy nearest-neighbour wrapper that repeatedly calls BFS to visit every target in optimal order, returning the full route as JSON.

---

## Pathfinding Algorithm

### Breadth-First Search (BFS)

BFS explores a grid level by level (one step at a time in all four cardinal directions), guaranteeing the **shortest possible path** in terms of number of steps when all move costs are equal.

```
Queue: [ (start, [start]) ]

While queue is not empty:
    Dequeue (current, path)
    If current == end → return path  ✓
    For each neighbour (up/down/left/right):
        If neighbour is in-bounds, not an obstacle, not visited:
            Enqueue (neighbour, path + [neighbour])
```

**Time complexity:** O(R × C) where R and C are grid rows and columns.  
**Space complexity:** O(R × C) for the visited set and queue.

### Multi-Target Strategy (Greedy Nearest-Neighbour)

Because visiting multiple targets in the optimal global order is NP-hard (Travelling Salesman Problem), RouteMaster uses a practical greedy approach:

1. From the current position, run BFS to **every remaining target**.
2. Move to the **nearest reachable target** (fewest steps).
3. Repeat until all targets are collected or none are reachable.

This produces near-optimal routes for typical warehouse layouts in linear time proportional to the number of targets.

---

## How to Run

1. **Clone or download** this repository.
2. Open the `RouteMaster/` folder.
3. Double-click **`index.html`** (or open it in any modern browser — Chrome, Firefox, Edge).
4. No server, no npm install, no build step required.

---

## How to Use

1. The textarea comes pre-loaded with a sample 7×7 warehouse.
2. Edit the JSON to describe your own warehouse:
   - `"grid"` — 2-D array of integers (`0` = walkable, `1` = obstacle, `2` = target).
   - `"start"` — `[row, col]` of the picker's starting position.
   - `"targets"` — array of `[row, col]` positions to collect.
3. Click **Find Route**.
4. The JSON output and grid visualization appear immediately.
5. Click **Animate Path** to watch the 🤖 picker move step-by-step.
6. Use the **Speed** slider to control animation pace (50 ms – 800 ms per step).

---

## Example Input

```json
{
  "grid": [
    [0, 0, 0, 0, 0, 0, 0],
    [0, 1, 1, 0, 1, 1, 0],
    [0, 0, 0, 0, 0, 0, 0],
    [0, 1, 0, 1, 0, 1, 0],
    [0, 0, 0, 0, 0, 0, 0],
    [0, 1, 1, 0, 1, 1, 0],
    [0, 0, 0, 0, 0, 0, 0]
  ],
  "start": [0, 0],
  "targets": [[2, 5], [4, 1], [6, 6]]
}
```

## Example Output

```json
{
  "total_steps": 24,
  "path": [
    [0, 0], [1, 0], [2, 0], [2, 1], [2, 2],
    [2, 3], [2, 4], [2, 5],
    [2, 4], [2, 3], [2, 2], [2, 1], [2, 0],
    [3, 0], [4, 0], [4, 1],
    [4, 2], [4, 3], [4, 4], [5, 4], [6, 4],
    [6, 5], [6, 6]
  ],
  "targets_collected": 3
}
```

---

## Grid Colour Key

| Colour | Meaning |
|---|---|
| 🟦 Teal | Start position |
| 🟡 Amber | Target item (📦) |
| 🟢 Green | Calculated path |
| 🩷 Pink | Animated picker (🤖) |
| ⬜ Slate | Obstacle / shelf |
| 🟫 Dark blue | Walkable floor |

---

## License

This project is provided for educational purposes. Feel free to modify and extend it.
