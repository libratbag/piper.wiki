# Does Piper support my device?

No. At least not directly. Piper is merely a front-end to the [libratbag](https://github.com/libratbag/libratbag) DBus interface (via a process called ratbagd). If your device does not show up in Piper, it is almost always because libratbag does not support your device. **Please file a bug against libratbag, not against piper.**

