# SORTER — Interactive Sorting Algorithm Visualizer

An interactive, dependency-free sorting visualizer built with HTML, CSS and JavaScript.

## Features
- Bubble, Selection, Insertion, Merge, and Quick Sort
- Random, nearly sorted, reversed, and duplicate-heavy datasets
- Array sizes from 8 to 100
- Animation speed control, pause/resume, stop, and regenerate
- Live comparisons, writes, and elapsed time
- Accessible buttons, keyboard focus states, and responsive design
- No installation, account, build step, or external services needed

## Run

Serve the project locally so the browser can load its JavaScript modules:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Algorithms

| Algorithm | Average | Worst | Extra space |
|---|---|---|---|
| Bubble | O(n²) | O(n²) | O(1) |
| Selection | O(n²) | O(n²) | O(1) |
| Insertion | O(n²) | O(n²) | O(1) |
| Merge | O(n log n) | O(n log n) | O(n) |
| Quick | O(n log n) | O(n²) | O(log n) stack average |

The displayed write count tracks writes back to the main visualized array. Animation operations are not intended as a precise benchmarking tool.

## Tests

A dependency-free test suite runs under Node.js:

```bash
node --test tests/sort.test.mjs
```

## License

MIT

## Reproduce the result

The 14 tests compare all five algorithms with expected sorted results on common, reversed, duplicate and seeded random arrays and exercise the data generator. To demonstrate the UI, choose duplicate-heavy data, run insertion sort, regenerate and run merge sort. Compare writes and comparisons rather than animation wall time.

Local verification (28 December 2026): `node --test tests/sort.test.mjs`; **14 tests passed** using Node 24. The suite checks the local implementation, not a deployed service.
