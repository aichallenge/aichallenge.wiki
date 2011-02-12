# Starter Package Strategy

The starter bots should reset all information for grids each turn then simply move each ant into the first available square adjacent to it, in the order of north, east, south then west.

## Improvement #1
Store information across turns like what squares have yet to be seen, where walls are and previously visible squares that currently had food or enemy ants when it went out of visibility range.

## Improvement #2
Very naively calculate which of each ants available adjacent squares is closest to an enemy, food or unseen square, simply by calculating the euclidean distance between squares and ignoring paths being blocked by walls.

## Improvement #3
This one involves slightly more work. For each ant, paint outwards until you see something attractive like an enemy, food or unseen square, then make the move placing you closer.
