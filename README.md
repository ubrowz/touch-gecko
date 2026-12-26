# Touch gecko

Geckos made of living cells, to play with on a phone: https://ubrowz.github.io/touch-gecko/

Tap an empty spot and a gecko grows there from a single cell, which can be any part of its body. Rub parts of it
away and the remaining cells grow them back.

No two alike: https://ubrowz.github.io/touch-gecko/kinds/ grows a different gecko with every tap. One trained rule grows
them all; eleven random numbers per gecko set its build, tail, colours, bands and the pose of its legs. Rub a whole leg off
and it grows back in a new pose: the page then draws a new number for that leg. Now and then a gecko
moves a leg: the page slowly changes that number, and the cells follow. This rule was trained on computer-made variations.

Play with the rule: https://ubrowz.github.io/touch-gecko/play/ lets you change the genome of a living gecko, damage the trained
rule and repair it again, and look at the sixteen numbers inside each cell.

How that works, without technical words, in an animation of 100 seconds: https://ubrowz.github.io/touch-gecko/how/

Every cell follows the same small trained rule (a neural cellular automaton). It only sees its neighbours, and it
learns its own place in the body from them, by counting on from the first cell. The counting is written by hand; the
growing, colouring and healing are learned. The animation replays recordings of the same rule. The method comes from
[Growing Neural Cellular Automata](https://distill.pub/2020/growing-ca/) (Mordvintsev et al., 2020).

`index.html`, `kinds/index.html`, `play/index.html` and `how/index.html` are complete pages; they run in the browser, with no server.
