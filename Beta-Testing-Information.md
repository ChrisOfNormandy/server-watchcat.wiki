The beta version of this project comes with some downsides. For starters, it's not entirely implemented and contains minor bugs.

This is a list of known problems and incorrect information.

## Installer Issues

The installer prompts you to run the following commands at the very end of installation:
```
Please run:   sudo cp watchcatpanel.service /lib/systemd/service/watchcatpanel.service
...
Please run:   sudo cp watchcatpanel.service /lib/systemd/service/watchcatbot.service
```
These are incorrect. It should be `/lib/systemd/system/...`.

Alternatively, if you are savvy with Linux, you could put them in `/etc/systemd/user` or `~/.config/systemd/user`, but this is dependent on use cases and, in general, these services can go anywhere as long as you set up a link for them. I just find it easiest to copy or move service files into `/lib/systemd/...`.