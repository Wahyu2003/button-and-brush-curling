# Winning strategy — best curling game

The judge compares entries pairwise from one contact sheet of the
screenshots (cover large on top) plus a short source outline, ranking:
1) a complete curling game visible in screenshots, 2) fun and depth,
3) feel and polish, 4) look and originality, 5) source structure.

So the build is screenshot-first and depth-second:

- Cover screenshot proves criterion 1 at a glance: top-down sheet,
  house with rings and button, stones of both teams, centre and corner
  guards, a brush trail, the dotted curl line, and a scoreboard showing
  end, hammer, score by end and stones left.
- The other screenshots each prove a different system: sweeping with
  the brush down mid-slide, an end scored with counting stones ringed,
  and the match result with restart.
- Depth is real curling, not decoration: hog line, back line, free
  guard zone with restore, hammer passing on a score and staying on a
  blank, only the closest team scoring, guards/draws/freezes/raises/
  takeouts/peels all worth playing.
- Feel: friction rises as the stone slows so draws hook late; sweeping
  cuts friction and straightens curl; collisions are elastic with spin
  transfer for hit-and-roll. The aim ghost is simulated on the same
  physics, so the weight set matches the shot played.
- The AI skip solves candidate shots by simulating them on the real
  physics and scoring the position left, hammer context included, so
  ends reward a plan instead of random throws.
- One static file, no libraries, no network: the source outline shows
  clearly named sections and functions for physics, rules, the shot
  solver, the AI skip, rendering, input and sound.
