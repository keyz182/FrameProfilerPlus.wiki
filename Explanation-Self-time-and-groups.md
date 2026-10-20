# Self time, per-tick figures and overlapping groups

The Groups tab answers a different question from the call tree. The call tree shows what happened in one place in the code. The Groups tab shows what a kind of thing costs across the whole tick. This page explains how to read its numbers.

## Self time

A group's time is its self time: the time spent in the group's own code. Time spent in calls nested inside it, of the same kind, is not counted. A thing can hold other things, such as a pawn that carries items. Each nested tick would otherwise count twice.

## Per tick

RimWorld can run more than one game tick in a frame. The tab divides a group's time by the number of game ticks in the frames you selected. So µs/tick is the cost of one game tick.

Per-tick figures describe simulation code only. Code that runs once per frame, such as drawing, runs whatever the tick count.

## Mean, p95 and worst

The mean hides spikes. RimWorld 1.7 runs some tick work only every few ticks, so a group can be cheap on most frames and costly on a few. The tab therefore also shows:

- **p95**: 95 % of the selected frames cost no more than this.
- **worst**: the slowest single frame, and its frame number.

A frame where the group did not run counts as zero. A large gap between the mean and the worst value means the cost comes in spikes. Use **Jump to worst frame** to look at one.

![One frame selected after the jump](images/groups-jump-to-frame.png)

## Groups overlap

Each root in the Groups tab is a separate view of the same time:

- **Things** times each thing's whole tick.
- **Job drivers** times each job driver's tick. A job driver runs inside its pawn's tick, so its time is also inside the Pawn rows under Things.
- **Comps** times each comp's tick. A comp runs inside its parent's tick, so its time is also inside the parent's row under Things.

For this reason the roots must not be added together. The grey note under each root says what it overlaps with.

## How the frames match

The tab tags each measurement with the frame number of the main thread. It matches the profiler's own frame record by that number. The profiler builds its frame records on a worker thread, so a count of completed frames would run behind when the game is slow. The frame number does not.

## See also

- [How to find the worst frame of a ThingDef](How-to-find-the-worst-frame-of-a-ThingDef)
- [Reference: tabs and rows](Reference-Tabs-and-rows)
