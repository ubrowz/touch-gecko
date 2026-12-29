# Touch gecko

Geckos made of living cells, to play with on a phone: https://ubrowz.github.io/touch-gecko/

Tap an empty spot and a gecko grows there from a single cell, which can be any part of its body. Rub parts of it
away and the remaining cells grow them back.

No two alike: https://ubrowz.github.io/touch-gecko/kinds/ grows a different gecko with every tap. One trained rule grows
them all; eleven random numbers per gecko set its build, tail, colours, bands and the pose of its legs. Rub a whole leg off
and it grows back in a new pose: the page then draws a new number for that leg. Now and then a gecko
moves a leg: the page slowly changes that number, and the cells follow. This rule was trained on computer-made variations.

Move the gecko: https://ubrowz.github.io/touch-gecko/move/ lets you pull a living gecko across the screen, or carry a few of its
cells elsewhere: the whole gecko grows there again, and the rest lets go. It can also turn: the
news of a turn runs from cell to cell. Growing is learned; the moving itself is written by hand.

The gecko and the fly: https://ubrowz.github.io/touch-gecko/fly/ shows a gecko that goes after a fly by itself. Only the cells
in its head see the fly; the news runs from neighbour to neighbour to one cell in the middle, which decides to turn or go on.
The rule of this gecko had extra lessons in staying whole while it moves; seeing, passing on and deciding are written by hand.

The gecko follows its nose: https://ubrowz.github.io/touch-gecko/scent/ is the same gecko, but nobody tells it where the fly is. The fly
gives off a scent that spreads from tile to tile and fades. The cells in the head smell only their own surroundings, and the gecko
wanders until it smells something. Sliders set the speed of the gecko, the speed of the fly and the reach of the scent.

A gecko on broken tiles: https://ubrowz.github.io/touch-gecko/broken/ lets you break tiles, one by one or by drawing a line. A broken tile holds nothing and
passes nothing on. The gecko lives on around it, feels a broken line in time, and finds a hole in it by the scent of the fly. If walking through
fails, one cell goes through and a new gecko grows from it. These rules are written by hand; the trained rule is the same. Behind a hole the
page shows the cells that grow back a little later than they really do, so that you can see what came through.

A family of geckos: https://ubrowz.github.io/touch-gecko/merge/ lets two geckos walk around until one bumps into the other. The one that bumps goes in where they
touch, and the other takes over its colour, bands or tail; the new recipe travels through it from cell to cell. Then a child is born: a second head grows at the tail,
the two halves part, and each grows the tail it misses. The child gets the traits that were not taken over. Nothing was trained for this: walking, going in, passing on
the recipe and being born are written by hand; the trained rule is the same.

One gecko becomes two: https://ubrowz.github.io/touch-gecko/split/ lets you cut a gecko, and both pieces grow into a whole one. Every cell knows its place in the
body, so the trained rule grows whatever is missing. The heartbeat is written by hand: a piece that no longer hears the heart chooses one of its own and goes its own
way. The page slows down while they grow back, so that you can see it happen.

Flip head and tail: https://ubrowz.github.io/touch-gecko/flip/ is the gecko that finds a fly by its scent, but if the fly is behind it, it does not turn. One message
goes from cell to cell: "your place in the body is now the other way round", and the trained rule rebuilds the head into a tail and the tail into a head. Halfway it
has a head at both ends. The message and the decision to flip are written by hand; nothing was trained for this.

How it works, from easy to deep: https://ubrowz.github.io/touch-gecko/discover/

1. [Nobody draws the gecko](https://ubrowz.github.io/touch-gecko/how/): an animation of 100 seconds, without technical words.
2. [How does it move?](https://ubrowz.github.io/touch-gecko/moving/): how a gecko of tiles that stay in place walks, turns and finds a fly, in six short steps
   with living geckos to try.
3. [Play with the rule](https://ubrowz.github.io/touch-gecko/play/): change the genome of a living gecko, damage the trained rule and
   repair it again, and look at the sixteen numbers inside each cell.
4. [Watching it learn](https://ubrowz.github.io/touch-gecko/learn/): grow the gecko with the rule as it was after 0, 10, 100 or 4,000 lessons.
5. [The maths of a gecko](https://ubrowz.github.io/touch-gecko/maths/): the whole rule in six steps, with the numbers of a real cell.
6. [What is it good for?](https://ubrowz.github.io/touch-gecko/uses/): applications of neural cellular automata, with sources and how far
   each one is, and a living piece of skin to touch.

Every cell follows the same small trained rule (a neural cellular automaton). It only sees its neighbours, and it
learns its own place in the body from them, by counting on from the first cell. The counting is written by hand; the
growing, colouring and healing are learned. The animation replays recordings of the same rule. The method comes from
[Growing Neural Cellular Automata](https://distill.pub/2020/growing-ca/) (Mordvintsev et al., 2020).

Every `index.html` is a complete page; it runs in the browser, with no server.
