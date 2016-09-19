# Kernel Design

## Approach

rnk has been design to be modular and easily extended by adding new drivers or new board supports.

In order to do this, the kernel has many abstraction layers.

## Layer 0 - Boot code

Boot code location is in the folder [boot](https://github.com/raphui/rnk/tree/master/boot).

This boot code is SoC specific and provide very early initialisation.

At the end, boot code call a non-return method that is board specific.

## Layer 1 - Board initialisation

Board init code location is in the folder [boards](https://github.com/raphui/rnk/tree/master/boards)

Each machine has its own implementation, this code mainly init CPU clocks and external RAM.