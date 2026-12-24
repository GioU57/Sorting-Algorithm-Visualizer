# Sorting Algorithm Visualizer — Development Log

A browser-based visualizer that shows how sorting algorithms work by using them to put a picture back together. Upload an image, split it into blocks, shuffle them, and watch the chosen algorithm rebuild it. Pick from 20 built-in algorithms or write your own.

This README is a build log for architecture decisions, implementation steps, and algorithm coverage. **Status:** planning is done and implementation has not started.

---

## How It Works

1. The uploaded image is cropped to a square and split into an N×N grid.
2. Each grid cell becomes one block, filled with the average color of its pixels.
3. The blocks are shuffled.
4. A sorting algorithm puts them back in order while the canvas shows every move.

---

## Project Architecture

* **Tech Stack:** HTML5, CSS3, and vanilla JavaScript (ES6+), with no build step
* **Core Files:**
  * `index.html` — Canvas, image upload, algorithm selector, sliders, and playback buttons
  * `styles.css` — Page layout and control styling
  * `main.js` — Image sampling, canvas drawing, sorting generators, and the animation runner
* **Data Flow:** `file → bitmap → blocks[] → sort generator → runner → canvas`

### Data Contracts

* **Block:** `{ color, home, key }`. `home` is the block's original index and never changes. `key` is the value being sorted.
* **Position:** a block's array index is its place on screen: `col = i % N`, `row = floor(i / N)`.
* **Operation:** what a sort yields at each step:
  * `{ type: 'compare', i, j }`
  * `{ type: 'swap', i, j }`
  * `{ type: 'write', i }`, for sorts that overwrite positions, such as merge and radix. The sort places the block before yielding

### Design Decisions

| Decision | Reason |
|---|---|
| Canvas instead of DOM bars | Thousands of moving DOM elements would lag |
| Generators instead of `async`/`await` | Speed, pause, and cancel are all handled in one place |
| Many steps per frame | A timer after every step would make large sorts take hours |
| Reassembly as the main mode | The returning picture makes each algorithm's progress easy to see |
| Flat-color blocks | Keeps the grid slider's effect obvious |
| Custom sorts run in a Web Worker | An endless loop in someone's code can be stopped without freezing the page |

---

## Development Roadmap & Build Log

### Phase 1: Image to Blocks
- [ ] **Step 1 — Scaffold the Page**
  - **Target:** `index.html`, `styles.css`
  - **Goal:** Lay out a 512×512 canvas beside the controls, stacked on small screens.
  - **Notes / Watch-outs:** Set the canvas size with HTML attributes, because CSS only stretches it. Load `main.js` with `defer`.
- [ ] **Step 2 — Load an Image**
  - **Target:** `main.js` → `loadImage`
  - **Goal:** Decode the chosen file and keep the original so it can be resampled.
  - **Notes / Watch-outs:** Handle files that aren't images, and allow the same file to be chosen twice.
- [ ] **Step 3 — Build the Blocks**
  - **Target:** `main.js` → `buildBlocks`
  - **Goal:** Center-crop the image and average each cell's color, with a slider from 8×8 to 128×128.
  - **Notes / Watch-outs:** Use power-of-two grids so blocks fit the canvas evenly. Fill the background white first for transparent images.
- [ ] **Step 4 — Draw and Shuffle**
  - **Target:** `main.js` → `drawBlock`, `drawAll`, `shuffle`
  - **Goal:** Draw the mosaic and scramble it with a Fisher–Yates shuffle.
  - **Notes / Watch-outs:** Move whole blocks, and never reassign `home`.

### Phase 2: Sorting Engine
- [ ] **Step 5 — Build the Animation Runner**
  - **Target:** `main.js` → `start`, `tick`, `cancel`
  - **Goal:** Run a set number of generator steps per frame, then repaint only the blocks that changed.
  - **Notes / Watch-outs:** Upload, grid change, shuffle, and sort must all cancel the current run first.
- [ ] **Step 6 — Add Bubble Sort**
  - **Target:** `main.js` → `bubbleSort`
  - **Goal:** Prove the runner works with the simplest algorithm.
  - **Notes / Watch-outs:** Compare `key`, not `home`. Swap only when the left key is strictly greater.
- [ ] **Step 7 — Add Quick Sort**
  - **Target:** `main.js` → `quickSort`
  - **Goal:** Add a fast algorithm that can handle the largest grids.
  - **Notes / Watch-outs:** Use a middle pivot, since a first or last pivot is slow on sorted input.
- [ ] **Step 8 — Connect the Controls**
  - **Target:** `index.html` + `main.js`
  - **Goal:** Wire up the algorithm dropdown, logarithmic speed slider, and buttons.
  - **Notes / Watch-outs:** Apply each algorithm's grid limit when either the algorithm or the grid changes.

### Phase 3: Expansion & Polish
- [ ] **Step 9 — Add the Remaining Algorithms**
  - **Target:** `main.js`
  - **Goal:** Implement every algorithm in the checklist below, starting with merge sort.
  - **Notes / Watch-outs:** Merge, radix, Tim, bucket, counting, and pigeonhole need the `write` operation. Counting and pigeonhole need a small key range, so don't offer them for hex values.
- [ ] **Step 10 — Add More Sort Keys**
  - **Target:** `index.html` + `main.js`
  - **Goal:** Sort by brightness, hue, or hex value as well as original position.
  - **Notes / Watch-outs:** These keys can tie, so equal blocks must never be swapped endlessly. Radix needs integer keys.
- [ ] **Step 11 — Add Playback and Visual Feedback**
  - **Target:** `main.js`, `styles.css`
  - **Goal:** Add pause and resume, highlights on active blocks, a finishing sweep, and live counts.
  - **Notes / Watch-outs:** Repaint highlighted blocks on the next frame so no marks are left behind.
- [ ] **Step 12 — Add Complexity Information**
  - **Target:** `index.html` + `main.js`
  - **Goal:** Show best, average, and worst time plus space complexity for the selected algorithm.
  - **Notes / Watch-outs:** Check the figures against the variant actually implemented.

### Phase 4: Custom Sorts
- [ ] **Step 13 — Let People Write Their Own Sort**
  - **Target:** `index.html` + `main.js`, plus a new `custom-sort-worker.js`
  - **Goal:** Add a code editor where a person writes a sort in plain JavaScript, then watches it run on their image.
  - **Helpers for the person's code:** `length`, `compare(i, j)`, `swap(i, j)`, `get(i)`, and `set(i, item)`. No generators needed.
  - **How it runs:** The worker runs the code on a copy of the blocks and records each operation. The existing runner then plays the recording back.
  - **Notes / Watch-outs:** Stop the worker after a time limit and cap the number of recorded operations. Show errors beside the editor. Check that the result is sorted and no blocks were lost or duplicated. Start with a working example, save the person's code in the browser, and never automatically run code that came from someone else.

---

## Algorithm Implementation Checklist

The goal is to implement all 20. Grid limits keep the slower algorithms watchable.

### First Version
- [ ] **Bubble Sort** (up to 64×64) — Swaps adjacent blocks that are out of order
- [ ] **Quick Sort** (up to 128×128) — Partitions around a pivot

### Fast Algorithms (up to 128×128)
- [ ] **Merge Sort** — Merges sorted runs into longer ones
- [ ] **Heap Sort** — Repeatedly extracts the largest block from a binary heap
- [ ] **Shell Sort** — Insertion sort over shrinking gaps
- [ ] **Comb Sort** — Bubble sort over shrinking gaps
- [ ] **Bitonic Sort** — Sorting network that needs a power-of-two block count
- [ ] **Radix Sort** — Sorts digit by digit without comparing blocks
- [ ] **Tim Sort** — Hybrid of merge and insertion sort
- [ ] **Bucket Sort** — Distributes blocks into buckets before sorting
- [ ] **Counting Sort** — Counts integer keys to find each position
- [ ] **Pigeonhole Sort** — Maps small integer keys directly to positions

### Quadratic Algorithms (up to 64×64)
- [ ] **Selection Sort** — Moves the smallest remaining block into place
- [ ] **Insertion Sort** — Grows a sorted section one block at a time
- [ ] **Gnome Sort** — Steps back and forth, swapping adjacent blocks
- [ ] **Cocktail Shaker Sort** — Bubble sort in both directions
- [ ] **Odd-Even Sort** — Alternates between odd and even adjacent pairs
- [ ] **Pancake Sort** — Sorts only by reversing sections from the start

### Just for Fun
- [ ] **Stooge Sort** (up to 16×16) — Recursively sorts overlapping two-thirds sections
- [ ] **Bogo Sort** (2×2) — Shuffles until sorted

### Custom
- [ ] **Your Own Sort** — Written by the person using the page (see Step 13)

---

## Credits

The algorithm selection is based on [Sort Visualizer](https://sortvisualizer.com/) ([source](https://github.com/Myphz/sortvisualizer), MIT License).

---

## Changelog

### [Unreleased]
* **2026-12-24:** Changed the concept from sorting bars to reassembling images. Replaced the DOM and `async`/`await` plan with canvas and generators, expanded the roadmap to 13 steps, and added odd-even, pancake, comb, stooge, and bogo sort. Set the goal of implementing all 20 algorithms plus custom sorts written by the person using the page.
* **2026-12-12:** Initialized repository and drafted 7-step implementation plan.
