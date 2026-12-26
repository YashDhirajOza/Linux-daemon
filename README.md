# Hound: a file watcher in C (unfinished)

**Hound** was meant to sit in the background on Linux and bark when a file changes.

So far `hound.c` checks its arguments and takes the file name out of a path. The main loop is a placeholder, and the program **does not compile yet**.

## The missing part

1. Create a watch with `inotify_init()` and `inotify_add_watch()`.
2. Read events in the loop.
3. Run as a daemon: `fork()`, `setsid()`, and close the standard streams.

If you want to learn Linux system calls, it is a good weekend exercise.

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
