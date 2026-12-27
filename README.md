# Conch Shell Genetic Algorithm

A small genetic algorithm I wrote in plain JavaScript back in 2016.


A triangle represents a conch shell. A population of random "snails" evolves until one of them has exactly the shape that fits the shell.

**[Run it on JSBin](https://jsbin.com/juhunu/edit?html,js,output)**

---

> **There is a new version.** In the new demo, there are more genes, and you can even draw the shell and hermit crabs evolve to fit it: [Hermit Crab Evolution](https://github.com/ecairol/hermit-crab-genetic-algorithm)

---

## How it works

Each snail is a triangle with 6 genes: the `x` and `y` values of its 3 corners.

```js
[2, 10, 2, 50, 25, 25] // the target shape
```

1. **Start:** The algorithm creates 5 snails with random genes from 1 to 50.
2. **Score:** The cost of a snail is the sum of the squared differences between its genes and the target. A lower cost is better.
3. **Breed:** The two best snails produce two children. The children replace the two worst snails.
4. **Mutate:** Each snail has a 50% chance to change one random gene by 1.
5. **Repeat:** A new generation starts every 60 ms, until one snail matches the target exactly.

The page shows the genes and the shape of every snail in the current generation.


## Run it locally

There is no build step and there are no dependencies.

```bash
git clone https://github.com/ecairol/conch-shell-genetic-algorithm.git
```

Then open `index.html` in a browser. The text on the page is in Spanish.


## Files

| File | Content |
|---|---|
| `index.html` | The page and the SVG shell |
| `logic.js` | The `Gene` and `Population` classes, and the target shape |

To try a different shell, change `target` in `logic.js` and the matching `polygon` in `index.html`.

## Known quirks

I keep the code as I wrote it in 2016, so these remain:

- **Crossover rarely mixes genes.** `mate()` uses the value of a gene as the cut position. Most values are larger than 6, so most children are copies of their parents. Mutation does most of the work.
- **The best snail can get worse.** Mutation also applies to the best snail of each generation.
- **The drawn shell and the target differ slightly.** One corner is at `y = 48` in the SVG and at `y = 50` in the target.

## Credits

By [Esteban Cairol](https://github.com/ecairol). Based on [Machine Learning: Introduction to Genetic Algorithms](http://burakkanber.com/blog/machine-learning-genetic-algorithms-part-1-javascript/) by Burak Kanber.
