# Degrees — Six Degrees of Kevin Bacon

**Find the shortest chain of movies connecting any two Hollywood actors, using BFS to solve the classic "six degrees of separation" problem on the IMDb graph.**

## The Problem

Given a database of actors and the movies they appeared in together, find the shortest path of shared movies between two actors — i.e., the minimum number of "hops" through co-starring relationships to connect them.

## What It Does

Loads IMDb data (people, movies, stars) from CSV files and finds the shortest connection path between two named actors using Breadth-First Search. Outputs the chain of intermediate movies and co-stars.

```
$ python degrees.py large
Loading data...
Data loaded.
Name: Emma Watson
Name: Jennifer Lawrence
3 degrees of separation.
1: Emma Watson and Daniel Radcliffe starred in Harry Potter and the Goblet of Fire
2: Daniel Radcliffe and James McAvoy starred in Victor Frankenstein
3: James McAvoy and Jennifer Lawrence starred in X-Men: Days of Future Past
```

## My Role

Solo — implemented `shortest_path` using a BFS frontier with a `Node` class tracking state and parent, and wrote the path reconstruction by backtracking from goal to start.

## Tech Stack

`Python` · `CSV` · `BFS (QueueFrontier)` · IMDb data (large: 8,000+ people / 9,000+ movies)

## The Hard Part

The IMDb graph is large and dense — many actors share multiple movies, producing a branching factor of hundreds. Pure BFS without a visited-set revisits the same nodes exponentially. The fix: maintain an `explored` set and skip any neighbor already visited before adding it to the frontier.

## How to Run

```bash
python degrees.py large    # full dataset
python degrees.py small    # small dataset for quick testing
```

## What I Learned

BFS guarantees the shortest path in an unweighted graph, but only if you also prevent revisiting nodes. Without the explored set, the queue grows without bound on graphs with cycles.

---

*CS50 AI with Python — Week 0: Search*
