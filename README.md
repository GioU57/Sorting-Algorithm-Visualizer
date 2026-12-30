# Sorting Algorithm Visualizer — Development Log

A browser-based visualizer that shows how sorting algorithms work by using them to put a picture back together. Upload an image, split it into blocks, shuffle them, and watch the chosen algorithm rebuild it. Pick from 20 built-in algorithms or write your own.

This README is a build log for architecture decisions, implementation steps, and algorithm coverage. **Status:** planning is done and implementation has not started.

---

## How It Works

1. The window takes on the uploaded image's exact size, and the image is split into a grid of nearly square blocks.
2. Each grid cell becomes one block, filled with the average color of its pixels.
3. The blocks are shuffled.
4. A sorting algorithm puts them back in order while the canvas shows every move.

---

## How I'm Building It

I'm writing the visualizer's code myself, with Gemini as a guide. It helps me work through ideas, explains the concepts, lays out the next step, and checks what I wrote. I do the coding in `index.html`, `styles.css`, and `main.js`.

Gemini also helps guide me through this README's plan, alongside a separate example page that I'm using as a visual reference. The example's code isn't in this repo.

The guiding comes from a skill in this repo, [`guideme`](.claude/skills/guideme/SKILL.md), which tells the AI to explain a change instead of writing it for me.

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
* **Position:** a block's array index is its place on screen: `col = i % cols`, `row = floor(i / cols)`.
* **Window:** the canvas is always the image's real size, 1:1. One image pixel is one pixel on the page, so nothing is cropped, stretched, or shrunk.
* **Grid:** the slider sets the number of blocks along the image's longer side. The shorter side follows the image's shape, rounded to whole blocks with a minimum of 1. A 1920×1080 image at 128 becomes 128×72.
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
| Match the image's size 1:1 | The window always fits the picture exactly. Cropping to a square would cut off the sides of wide and tall photos |
| Limits set by total blocks | The number of blocks decides how long a sort takes, whatever the image's shape |
| Flat-color blocks | Keeps the grid slider's effect obvious |
| Custom sorts run in a Web Worker | An endless loop in someone's code can be stopped without freezing the page |

---

## Development Roadmap & Build Log

### Phase 1: Image to Blocks
- [ ] **Step 1 — Scaffold the Page**
  - **Target:** `index.html`, `styles.css`
  - **Goal:** Lay out a canvas beside the controls, stacked on small screens.
  - **Notes / Watch-outs:** Set the canvas's own width and height, because CSS only stretches it. Don't give it a fixed size here, since Step 3 sizes it for each image. Load `main.js` with `defer`.
- [ ] **Step 2 — Load an Image**
  - **Target:** `main.js` → `loadImage`
  - **Goal:** Decode the chosen file and keep the original so it can be resampled.
  - **Notes / Watch-outs:** Handle files that aren't images, and allow the same file to be chosen twice.
- [ ] **Step 3 — Match the Window to the Image**
  - **Target:** `main.js` → `resizeWindow`, `styles.css`
  - **Goal:** Make the canvas exactly the image's size, 1:1, every time a new image is loaded.
  - **Notes / Watch-outs:** Images bigger than the space beside the controls must scroll inside their own box, never shrink and never make the whole page scroll sideways. Let people drag the picture to look around. Changing a canvas's size clears it, so redraw afterwards. Try a tiny icon, a very tall image, and a large photo.
- [ ] **Step 4 — Build the Blocks**
  - **Target:** `main.js` → `buildBlocks`
  - **Goal:** Average each cell's color, with a slider from 8 to 256 blocks along the longer side.
  - **Notes / Watch-outs:** Double the count at each slider step. At full size, block edges rarely land on whole pixels, so round them, and have neighboring blocks share the same rounded edge so there are no gaps. Blocks may differ by a pixel. Never use more blocks than the image has pixels. Fill the background white first for transparent images.
- [ ] **Step 5 — Draw and Shuffle**
  - **Target:** `main.js` → `drawBlock`, `drawAll`, `shuffle`
  - **Goal:** Draw the mosaic and scramble it with a Fisher–Yates shuffle.
  - **Notes / Watch-outs:** Move whole blocks, and never reassign `home`.

### Phase 2: Sorting Engine
- [ ] **Step 6 — Build the Animation Runner**
  - **Target:** `main.js` → `start`, `tick`, `cancel`
  - **Goal:** Run a set number of generator steps per frame, then repaint only the blocks that changed. On very fine grids, update the pixels in one batch instead of drawing each block.
  - **Notes / Watch-outs:** Upload, grid change, shuffle, and sort must all cancel the current run first.
- [ ] **Step 7 — Add Bubble Sort**
  - **Target:** `main.js` → `bubbleSort`
  - **Goal:** Prove the runner works with the simplest algorithm.
  - **Notes / Watch-outs:** Compare `key`, not `home`. Swap only when the left key is strictly greater.
- [ ] **Step 8 — Add Quick Sort**
  - **Target:** `main.js` → `quickSort`
  - **Goal:** Add a fast algorithm that can handle the largest grids.
  - **Notes / Watch-outs:** Use a middle pivot, since a first or last pivot is slow on sorted input.
- [ ] **Step 9 — Connect the Controls**
  - **Target:** `index.html` + `main.js`
  - **Goal:** Wire up the algorithm dropdown, logarithmic speed slider, exact speed input, and buttons.
  - **Speed input:** A number box beside the slider sets the exact steps per frame, from 0.1 to 100,000. The slider covers 1 to 10,000, and changing either one updates the other. A value below 1 waits between steps, so 0.1 means one step every 10 frames.
  - **Notes / Watch-outs:** Apply each algorithm's block limit when the algorithm, grid, or image changes. Apply a typed speed on Enter or when the box loses focus, and correct empty or out-of-range values. End a frame's steps early if they take longer than about 12 ms, so high speeds don't freeze the page.

### Phase 3: Expansion & Polish
- [ ] **Step 10 — Add the Remaining Algorithms**
  - **Target:** `main.js`
  - **Goal:** Implement every algorithm in the checklist below, starting with merge sort.
  - **Notes / Watch-outs:** Merge, radix, Tim, bucket, counting, and pigeonhole need the `write` operation. Counting and pigeonhole need a small key range, so don't offer them for hex values.
- [ ] **Step 11 — Add More Sort Keys**
  - **Target:** `index.html` + `main.js`
  - **Goal:** Sort by brightness, hue, or hex value as well as original position.
  - **Notes / Watch-outs:** These keys can tie, so equal blocks must never be swapped endlessly. Radix needs integer keys.
- [ ] **Step 12 — Add Playback and Visual Feedback**
  - **Target:** `main.js`, `styles.css`
  - **Goal:** Add pause and resume, highlights on active blocks, a finishing sweep, and live readouts for percent in place, compares, moves, and time taken.
  - **Notes / Watch-outs:** Repaint highlighted blocks on the next frame so no marks are left behind. Time only runs while a sort is playing: stop it on pause and reset it on shuffle. It depends on the speed slider, so it measures the animation and not the algorithm's real speed.
- [ ] **Step 13 — Add Complexity Information**
  - **Target:** `index.html` + `main.js`
  - **Goal:** Show best, average, and worst time plus space complexity for the selected algorithm.
  - **Notes / Watch-outs:** Use the complexity table below, and check it against the variant actually implemented.
  - **Explainer:** Add a "What do these mean?" button at the bottom of the page. It opens a panel that explains time and space complexity in plain words, shows how to work them out from code, and uses the selected algorithm as the example. Use a native `<dialog>`, which handles the Escape key and keyboard focus.

### Phase 4: Custom Sorts
- [ ] **Step 14 — Let People Write Their Own Sort**
  - **Target:** `index.html` + `main.js`, plus a new `custom-sort-worker.js`
  - **Goal:** Add a code editor where a person writes a sort in plain JavaScript, then watches it run on their image.
  - **Helpers for the person's code:** `length`, `compare(i, j)`, `swap(i, j)`, `get(i)`, and `set(i, item)`. No generators needed.
  - **How it runs:** The worker runs the code on a copy of the blocks and records each operation. The existing runner then plays the recording back.
  - **Notes / Watch-outs:** Stop the worker after a time limit and cap the number of recorded operations. Show errors beside the editor. Check that the result is sorted and no blocks were lost or duplicated. Start with a working example, save the person's code in the browser, and never automatically run code that came from someone else.
- [ ] **Step 15 — Estimate a Custom Sort's Complexity**
  - **Target:** `custom-sort-worker.js` + `main.js`
  - **Goal:** Run the person's sort at doubling sizes (such as 64 to 1,024 blocks), count its operations, and show the growth curve that fits best.
  - **Method:** Test shuffled, sorted, and reversed input separately. If doubling the blocks roughly doubles the operations, growth is about O(n). If it quadruples them, growth is about O(n²).
  - **Notes / Watch-outs:** Label the result "Estimated", because measurements can't prove a Big-O. Only helper calls are counted. Show space as "Not measured", because the page can't see what memory the code uses. Show "Couldn't estimate" if a run hits the time limit.

---

## Algorithm Implementation Checklist

The goal is to implement all 20. Limits are total blocks (`cols × rows`), so they work for any image shape, and they keep the slower algorithms watchable.

### First Version
- [ ] **Bubble Sort** (up to 4,096 blocks) — Swaps adjacent blocks that are out of order
- [ ] **Quick Sort** (up to 65,536 blocks) — Partitions around a pivot

### Fast Algorithms (up to 65,536 blocks)
- [ ] **Merge Sort** — Merges sorted runs into longer ones
- [ ] **Heap Sort** — Repeatedly extracts the largest block from a binary heap
- [ ] **Shell Sort** — Insertion sort over shrinking gaps
- [ ] **Comb Sort** — Bubble sort over shrinking gaps
- [ ] **Bitonic Sort** — Fixed network of compares and swaps (see note below)
- [ ] **Radix Sort** — Sorts digit by digit without comparing blocks
- [ ] **Tim Sort** — Hybrid of merge and insertion sort
- [ ] **Bucket Sort** — Distributes blocks into buckets before sorting
- [ ] **Counting Sort** — Counts integer keys to find each position
- [ ] **Pigeonhole Sort** — Maps small integer keys directly to positions

### Quadratic Algorithms (up to 4,096 blocks)
- [ ] **Selection Sort** — Moves the smallest remaining block into place
- [ ] **Insertion Sort** — Grows a sorted section one block at a time
- [ ] **Gnome Sort** — Steps back and forth, swapping adjacent blocks
- [ ] **Cocktail Shaker Sort** — Bubble sort in both directions
- [ ] **Odd-Even Sort** — Alternates between odd and even adjacent pairs
- [ ] **Pancake Sort** — Sorts only by reversing sections from the start

### Just for Fun
- [ ] **Stooge Sort** (up to 256 blocks) — Recursively sorts overlapping two-thirds sections
- [ ] **Bogo Sort** (4 blocks) — Shuffles until sorted. Needs its own tiny grid, below the slider's minimum

### Custom
- [ ] **Your Own Sort** — Written by the person using the page (see Step 14)

### Bitonic Sort and Image Shape
The usual bitonic sort only works with a power-of-two number of blocks, and a grid like 128×72 (9,216 blocks) isn't one. Cropping to a square would fix that, but the window always matches the whole image (Step 3). Instead, use the variant where every comparison points the same way. It works with any number of blocks by skipping partners past the end.

---

## Complexity Reference

`n` is the number of blocks, `k` is the key range (or the bucket count for bucket sort), `d` is the number of digits, and `b` is the radix base. Space means extra memory beyond the blocks themselves.

| Algorithm | Best | Average | Worst | Space |
|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) |
| Shell | O(n log n) | Depends on gaps | O(n²) | O(1) |
| Comb | O(n log n) | O(n²) | O(n²) | O(1) |
| Bitonic | O(n log² n) | O(n log² n) | O(n log² n) | O(1) |
| Radix | O(d(n + b)) | O(d(n + b)) | O(d(n + b)) | O(n + b) |
| Tim | O(n) | O(n log n) | O(n log n) | O(n) |
| Bucket | O(n + k) | O(n + k) | O(n²) | O(n + k) |
| Counting | O(n + k) | O(n + k) | O(n + k) | O(n + k) |
| Pigeonhole | O(n + k) | O(n + k) | O(n + k) | O(n + k) |
| Selection | O(n²) | O(n²) | O(n²) | O(1) |
| Insertion | O(n) | O(n²) | O(n²) | O(1) |
| Gnome | O(n) | O(n²) | O(n²) | O(1) |
| Cocktail Shaker | O(n) | O(n²) | O(n²) | O(1) |
| Odd-Even | O(n) | O(n²) | O(n²) | O(1) |
| Pancake | O(n²) | O(n²) | O(n²) | O(1) |
| Stooge | O(n^2.71) | O(n^2.71) | O(n^2.71) | O(log n) |
| Bogo | O(n) | O(n × n!) | Unbounded | O(1) |
| Your Own Sort | Estimated | Estimated | Estimated | Not measured |

These figures assume:
* Bubble, cocktail shaker, and odd-even stop early after a pass with no swaps.
* Quick sort handles the smaller side first. Otherwise its worst-case space is O(n).
* Heap and bitonic use loops instead of recursion.
* Shell sort halves its gap each round.
* Bucket sort's average assumes evenly spread keys and about as many buckets as blocks.

---

## Credits

The algorithm selection is based on [Sort Visualizer](https://sortvisualizer.com/) ([source](https://github.com/Myphz/sortvisualizer), MIT License).

---

## Changelog

### [Unreleased]
* **2026-12-28:** Added Step 3: the window always matches the image's real size, 1:1. Later steps moved up by one, so there are now 15. Bitonic sort keeps the whole image instead of cropping it to a square.
* **2026-12-24:** Changed the concept from sorting bars to reassembling images. Replaced the DOM and `async`/`await` plan with canvas and generators, expanded the roadmap to 14 steps, and added odd-even, pancake, comb, stooge, and bogo sort. Set the goal of implementing all 20 algorithms plus custom sorts written by the person using the page. Images now keep their shape instead of being cropped to a square, grids go up to 256 blocks on the longer side, and limits count total blocks. Added a complexity reference and a plan to estimate complexity for custom sorts. Moved the `guideme` skill to `.claude/skills` and described how Claude is used.
* **2026-12-12:** Initialized repository and drafted 7-step implementation plan.
