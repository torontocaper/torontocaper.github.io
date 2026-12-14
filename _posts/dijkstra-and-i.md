---
aliases:
tags:
title: Dijkstra and I
---
# Do you know about Dijkstra's algorithm? 

I imagine it depends very much on your background

Game developer? Probably

Mathematician? Almost certainly

Journalist? Less likely

It's a way of finding the shortest path between two points

Depends on knowing the distance between each cell and its immediate neighbors

# What does this have to do with basketball? 

The general idea for my game is "turn-based, tactical basketball."

Meaningful decisions about energy, spacing, strengths and weaknesses

Movement

How much it "costs" to move around the court 

# how it works 

In my case, I wanted something simple and memorable that players could immediately grasp

2 steps to go left or right, up or down (orthogonal) 

3 steps to move diagonally

This arises more or less from Pythagoras' theorem

The more accurate diagonal cost would be 2\*√2, but w who can remember that?