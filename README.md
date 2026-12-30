# Rubik's Cube Solver Comparison

I searched Google for "rubiks cube solver" and tried the same
4 scrambles on the web solvers that came up. This is a small test,
not a ranking.

- **Tested:** 30 December 2026
- **Device:** Qualcomm Snapdragon 845, Google Chrome browser
- **Moves:** a half turn (R2) counts as one move
- **Time:** rough, from pressing Solve until the solution appears

Scrambles (white on top, green in front):

- 7 moves: `R L' F B' D' F' B`
- 17 moves: `D2 R' U R2 D' R' D F L D' L' F2 R' F2 D F' R'`
- 19 moves: `F' R U' L U R2 F' B2 D2 R2 U' F D' B D' B' U2 D' R2`
- 20 moves: `B2 U2 D2 R' U' B' D L F' U L2 U R' L B2 R' L2 D2 L2 D2`
(number of moves is the optimal solution confirmed with IDA solver)

## Results (moves / time to search solution)

| Solver | 7: moves / time | 17: moves / time | 19: moves / time | 20: moves / time |
|---|---|---|---|---|
| rubiks-cube-solver.com | 9 / 5s | 19 / 5s | 21 / 35s | 21 / 44s |
| grubiks.com | 9 / 1s | 21 / 1s | 20 / 1s | 21 / 1s |
| ruwix.com | 9 / 5s | 19 / 5s | 21 / 35s | 21 / 35s |
| solver.cubeunstuck.com | 7 / <1s | 18 / <1s | 19 / <1s | 20 / 2s |
| solvemycube.app | 9 / <1s | 22 / <1s | 21 / <1s | 22 / <1s |
| cube-solver.org | 7 / 0.3s | 19 / 1.8s | 21 / 1.5s | 21 / 1.5s |
| puzzletip.com | 9 / <1s | 19 / 1s | 21 / 2s | 22 / 2s |
| twistycube.com | 7 / <1s  | 19 / 1s | 20 / 1s | 21 / 2s |

Some notes after testing these solvers.

grubiks.com - is not the first in the list but it was the most challenging to test. It has no option to enter algorithm for scramble AND camera scan was not working. It was constantly saying that number of colors was incorrect and samples that it shows have all valid colors. Only after first 2-3 attempts I found out that behind ads above there is a guideline on how to scan. But it is totally invisible. Still it did not help to scan cube. After 10 minutes and no success I just colored all sides for each test.

rubiks-cube-solver.com looks like a bit more modern version of ruwix.com but both are so slow. You had to wait 30+ seconds for any complex cube. Also ruwix.com hides the algorithm field in mobile view. I spent extra time just to figure out where it got lost.

solver.cubeunstuck.com - there is no algorithm on home page and first two times I just scanned cube. This scanner works great compared to grubiks. And later I found My algorithm icon on the solve screen that lets you enter any algorithms so I tested remaining scrambles via this button. That solver has much better UI/UX for mobile use.

solvemycube.app - was easy to test algorithm, just had to scroll on mobile phone to find all buttons. It was the fastest to give results but the results were far from optimal.

cube-solver.org - the solve time was the easiest to test. It shows exact time spent to find solution.
