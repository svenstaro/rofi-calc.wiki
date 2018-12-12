In some OS distributions, the provided version of `libqalculate` may be quite old, cause dependency errors.

E.g. in Ubuntu 18.04 the currently distributed version is [0.9.10-1](https://launchpad.net/ubuntu/bionic/+source/libqalculate).

To work around this problem, you should install `libqalculate` form source, as per the instructions in the [project site](https://github.com/Qalculate/libqalculate).

Additionally, since `rofi-calc` looks for the `qalc` executable in `/usr/bin/qalc` you must add a symbolic link from wherever you installed your `qalc` binary.
e.g. `sudo ln -s /usr/local/bin/qalc /usr/bin/qalc`