# Does Piper support my device?

No. At least not directly. Piper is merely a front-end to the [libratbag](https://github.com/libratbag/libratbag) DBus interface (via a process called ratbagd). If your device does not show up in Piper, it is almost always because libratbag does not support your device. **Please file a bug against libratbag, not against piper.**

# My device doesn't work with Piper

99% of the time, this is an issue with libratbag. Always check with ``ratbagctl list`` and ``ratbagctl info`` to see what ratbagd exposes via dbus. If your mouse does not show up or shows up with incomplete information, the issue it with libratbag. See "Does Piper support my device"

# I'm missing some dependencies

To build piper, you need a few *development packages*, not just the run-time packages. For example, if meson complains with `Native dependency 'pygobject-3.0' not found`, you need the `pygobject3-devel` package on Fedora or its siblings on Debian-based distributions. Read through this blog post here: https://who-t.blogspot.com/2018/07/meson-fails-with-native-dependency-not-found.html, it outlines how to identify and fix the problem.