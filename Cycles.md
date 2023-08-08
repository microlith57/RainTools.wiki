# Cycles

RainTools introduces a concept of _cycles_.
These are anything that follows a repeating 'circular' pattern over time — like the day/night cycle, the phases of the moon, or the seasons.
They are stored as numbers in the save data, with the integer part being analogous to the current day, and the decimal part being the time of day.
This number is the cycle progression.

You can get, set, and debug cycle progressions with the `cycleset`, `cycleget`, and `cycledbg` commands.
Currently debugging a cycle doesn't do anything.

# Cycle Controllers

