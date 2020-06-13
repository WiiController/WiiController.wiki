The old wjoy driver incorrectly calibrated the two analog sticks on Wii U Pro controllers, which appeared to report non-standard min and max tilt.

Thanks to some work done on [JustinBis/wjoy-foohid](https://github.com/JustinBis/wjoy-foohid), this problem is essentially solved, but with one small caveat: **whenever you reconnect the controller, you must calibrate the analog sticks by moving each around once in a complete circle**. WiiController uses this data to understand the full extent of the each stick's range of motion.

If you encounter any other problems, please [report them as GitHub issues](https://github.com/WiiController/WiiController/issues/new).