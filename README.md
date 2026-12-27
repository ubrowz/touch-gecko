# Touch gecko

Geckos made of living cells, to play with on a phone: https://ubrowz.github.io/touch-gecko/

Tap an empty spot and a gecko grows there from a single cell, which can be any part of its body. Rub parts of it
away and the remaining cells grow them back.

No two alike: https://ubrowz.github.io/touch-gecko/kinds/ grows a different gecko with every tap. One trained rule grows
them all; eleven random numbers per gecko set its build, tail, colours, bands and the pose of its legs. Rub a whole leg off
and it grows back in a new pose: the page then draws a new number for that leg. Now and then a gecko
moves a leg: the page slowly changes that number, and the cells follow. This rule was trained on computer-made variations.

Gecko in the labyrinth: https://ubrowz.github.io/touch-gecko/labyrinth/ has two games in the dark. In one, a floor without a map
shows you the way: every tile only listens to its neighbours. In the other, you switch on the light for a few seconds and learn
the way by heart. Some treasures are liars. The rule of the floor is written by hand, nothing is trained.

How it works, from easy to deep: https://ubrowz.github.io/touch-gecko/discover/

1. [Nobody draws the gecko](https://ubrowz.github.io/touch-gecko/how/): an animation of 100 seconds, without technical words.
2. [Play with the rule](https://ubrowz.github.io/touch-gecko/play/): change the genome of a living gecko, damage the trained rule and
   repair it again, and look at the sixteen numbers inside each cell.
3. [Watching it learn](https://ubrowz.github.io/touch-gecko/learn/): grow the gecko with the rule as it was after 0, 10, 100 or 4,000 lessons.
4. [The maths of a gecko](https://ubrowz.github.io/touch-gecko/maths/): the whole rule in six steps, with the numbers of a real cell.
5. [What is it good for?](https://ubrowz.github.io/touch-gecko/uses/): applications of neural cellular automata, with sources and how far
   each one is, and a living piece of skin to touch.

Every cell follows the same small trained rule (a neural cellular automaton). It only sees its neighbours, and it
learns its own place in the body from them, by counting on from the first cell. The counting is written by hand; the
growing, colouring and healing are learned. The animation replays recordings of the same rule. The method comes from
[Growing Neural Cellular Automata](https://distill.pub/2020/growing-ca/) (Mordvintsev et al., 2020).

Every `index.html` is a complete page; it runs in the browser, with no server.
