<<<<<<< HEAD
# Sliding-puzzle-Game
A sliding puzzle is a small, interactive browser game where a square grid of tiles is scrambled and the player slides tiles into the empty space to reassemble an image or order the numbers. This description explains the game idea, user experience, technical design, and implementation notes for building it with HTML, CSS and vanilla JavaScript.
=======
# slidingpuzzle

This is a multi-sized grid puzzle and involves an AI to solve the grid.

**Note:** If you experience lagging on the web page, just replace the image by uploading your image. Don't ask me why, but it fixes the issue for some reason. 
$~$

**The Algorithm for AI**

A* search algorithm is implemented and the heuristic used is Manhattan distance. [More info here.](https://en.wikipedia.org/wiki/A*_search_algorithm#:~:text=A*%20is%20an%20informed%20search,shortest%20time%2C%20etc.)

$~$

**Limitation of the Algorithm**

The algorithm can only solve sized 2 and 3 grids quickly. Above that, it requires more time and demands space and processing power which, in my case, crashes web browser. Thus, disabling this feature for grid sizes 4 and above.

$~$

**Solution to the problem**
- [ ] Implement a dynamic programming approach.

$~$
>>>>>>> f11c20f (Sliding puzzle game)
