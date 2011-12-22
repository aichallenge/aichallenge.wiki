# CPU time versus real time

CPU time and real time are two ways of measuring a bot's time spent on computing its output.

CPU time is of course a better way of proceeding, as real time is also subject to random fluctuations, such as the cpu deciding to switch to another process, or another bot being computationally heavy.

On the other hand, cpu time also has some drawbacks. First of all, it is not as easy to implement as real time-based timeout. And bots may troll things such as "sleep(100000)", just to slow the competition.

So, a mixed approach could be useful : base timeout on cpu time, but add another timeout based on real time, with a limit increased by a factor of ten, for example.

# CPU time implementation - client side

Clients may simply use the tools provided by their languages to measure cpu time. However, it may be difficult to do for some languages, such as C having no standard portable function allowing to do so.

So, it should be a requirement for the starter packages to include a function that returns cpu time (in seconds, by using a floating point return) from an arbitrary point before or equal to the beginning of the game.

This section will show examples of what can be done, depending on the language used.

Any untested example should be written as being so.

## C, C++, C++11

```
// (By Equinoxe)
#ifndef _WIN32
// Would require additional testing
#include <assert.h>
#include <time.h>
#include <sys/times.h>
double gettime() {
    struct tms t;
    assert(times(&t) != (clock_t) -1);
    return (double) (t.tms_utime + t.tms_stime) / CLOCKS_PER_SEC;
}
#else
// Warning : Untested code
#include <windows.h>
double gettime() {
    FILETIME fu, fk, fd1, fd2; // User, Kernel, Dummies
    assert(GetProcessTimes(GetCurrentProcess(), &fd1, &fd2, &fk, &fu));
    __int64 it = ((fu.dwHighDateTime << 32) | fu.dwLowDateTime)
               + ((fk.dwHighDateTime << 32) | fk.dwLowDateTime);
    FILETIME ft; // Total time
    t.dwHighDateTime = it >> 32;
    t.dwLowDateTime = it & 0xFFFFFFFF;
    SYSTEMTIME st; // Total time
    assert(FileTimeToSystemTime(&ft, &st));
    return (double) (st.wMilliseconds
                   + 1000 * (st.wSecond
                           + 60 * (st.wMinute
                                 + 60 * (st.wHour
                                       + 24 * (st.wDay)))))
           / 1000;
}
#endif
```

## Python

```
# (By Equinoxe)
# Fully tested
import os

def gettime():
    t = os.times()
    return t[0] + t[1]
```

## Java

Use http://docs.oracle.com/javase/6/docs/jre/api/management/extension/com/sun/management/OperatingSystemMXBean.html ?

## OCaml

```
(* (By Equinoxe) *)
(* Warning : Untested code -- And maybe even wrong syntax *)
let gettime = Unix.times.tms_utime + Unix.times.tms_stime
```

## Ruby

```
# (By Frantic)
def gettime()
    t = Process.times
    return t.cutime
end
```

# CPU time implementation - server side

Here is the code which should be adapted to the game engine.
It manages both cpu time and real time - with a real time limit of ten
times the cpu time limit

```
# (By Equinoxe)
# Warning : Untested code
import os, time, threading, psutil

running = True # Set this to False at the end of the game
turn_time = 1 # Set this to turn time (in seconds)
bots_starts = {} # Set this to time.time() after sending the input
                 # to the bot with the pid as the key

bots = [] # Will contain the bots's psutil.Process
bots_lock = threading.Lock()
bots_locks = {} # Will contain one lock per bot

def kill_bot(pid):
    bots_locks[pid].acquire()
    # Kill bot with pid `pid'
    bots_locks[pid].release()
    bots_lock.acquire()
    bots.remove(pid)
    bots_lock.release()

def check_active_bots():
    global running, bots
    while running:
        for bot in bots:
            cputimes = bot.get_cpu_times()
            cputime = times.user + times.system
            if cputime > turn_time or time.time() - bots_starts[bot.pid] > turn_time * 10:
                kill_bot(bot.pid)
        os.sleep(turn_time / 50) # Don't use too much CPU by checking
        # timeouts but don't allow a too big failure. The bot will be
        # allowed between turn_time and turn_time * 51 / 50 seconds

# Fork to all bots - and only to bots

bots = psutil.Process(os.getpid()).get_children()
bots_locks  = {bot.pid: threading.Lock() for bot in bots}
bots_starts = {bot.pid: time.time()      for bot in bots}
check_active_bots_thread = threading.Thread(target=check_active_bots)
check_active_bots_thread.start()

# Run game by sending inputs to and reading outputs from the bots not
# killed yet - make sure to lock bots_lock each time you access bots, and
# to lock bots_locks[bot_pid] each time you access a bot's process

running = False
check_active_bots_thread.join()
```