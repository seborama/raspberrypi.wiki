I recently updated my Pi:

```bash
apt update >/dev/null 2>&1 && apt list --upgradable -a
apt full-upgrade
```

Since then, I noticed that restoring my `dump` backup with the `restore` command crashed when it attempted to set ext4 extended attributes to the `ping` utility in `/bin/ping`.


At the time, `dump` / `restore` was my backup solution of choice. While I had a back up file of my root partition I was unable to restore it to my backup SD card - as good as useless as a result!

I used the `strace` utility to get more insight about the issue and concluded that the `restore` utility was trying to access `libc` functions with an incorrect offset and it crashed as a result.

The source code in `restore/xattr.c` has this comment:
```c
/*
 * xattr syscalls do not exist yet in libc, get our own copy here,
 * taken from libattr.
 */
```

A small change to this file allowed me to compile `restore`, resolve the crash and restore my backup.

Note that `dump` / `restore` is not actively maintained. I contacted [Stelian Pop](https://dump.sourceforge.io/), the last known maintainer who kindly indicated that he is no longer maintaining the code and a new maintainer has (had?) taken over. Since the change I made is trivial, an active maintainer would have already taken care of it. This indicates to me that raising an issue with a patch is unlikely to be taken action on.

Should you face this issue, and for convenience only, I've checked in the amended version of `restore/xattr.c` in this repo, under [restore_fix](/seborama/raspberrypi/tree/master/restore_fix).
