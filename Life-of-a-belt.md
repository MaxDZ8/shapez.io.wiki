# Creation
TODO

# Living
TODO

# Rendering
game > systems > belt.js
BeltSystem.drawChunk:549

Fairly straightforward idea.
Belts are collected per-cell into chunks. I consider this to be standard type composition. 
If the chunk contains 49 cells, it will require 49 draw calls, each one filing a cell.

I'd like to isolate some meaningful example, more investigations needed.


# Notes
As of commit 18f7ff1fea305b7912b225efe8467055b4e9faad (22 apr 2022 09:44)