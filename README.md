# Mac runner test

I'm using this branch to see whether GitHub starts Mac jobs sooner for my Lunchbox Labs org than for my personal account. The same branch exists in [lunchbox-labs/.github](https://github.com/lunchbox-labs/.github/tree/mac-runner-test) and [TheLunchTrae/ide-configs](https://github.com/TheLunchTrae/ide-configs/tree/mac-runner-test), and each round pushes to both at the same moment.

Each push starts two tiny jobs on `xcode-27`, the runner my Compasslet app uses, and one on Ubuntu to show whether Actions is slow in general.

This branch isn't meant to be merged. I'll delete it when the test is over.
