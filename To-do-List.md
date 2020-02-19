# A high-level view of things that need doing

More concrete-ified items are filed as Github issues. https://github.com/jkominek/fdbfs/issues

## Maximum importance

* Eliminate All Bugs
  * It isn't a filesystem if it loses data. Remember, /dev/null is web scale.
* Implement all FUSE operations
  * Once we've covered all the FUSE operations without horrifying rewrites or mangling the code base, we'll have reasonable confidence that the design works.
* Automated test suites
  * Should be able to run warning-free under Valgrind
  * All the test suites we can find; aiming for (hand-wave) POSIX compatibility. As a practical matter, compatibility with user space code written against the major filesystems of the day (ext4 & ZFS?) is fine.
  * Really need to get these things automated. We want to confirm the correctness of everything after every single commit. At least to master.
* Correct liveness and garbage collection
  * For garbage collection of unlinked inodes (+ data/xattrs), and locks, every garbage collector thread needs to be able to determine which other processes have died. There's not much hurry to it.
  * Liveness plan:
    * Every process updates its liveness record every few seconds. Every other process reads the whole table, tracking their own local time at which they last saw a change. If they don't see a change "soon" enough, they'll poke the process to request an update. No response after a delay will be interpreted as failure, and the liveness record of the other process will be deleted (which should cause it to terminate right as soon as it has any communication with fdb).
    * Considering the other delays can probably be set to multiple seconds by default, the ping mechanism is probably unnecessary, but should cover the case of even wild clock variations. (Linux should use `CLOCK_BOOTTIME`, other systems `CLOCK_MONOTONIC` or similar, to ensure no slew/jumps.)

## Icing on the cake

* cmake
  * Generally cleaning up the build process would make it easier to folks to try / start working on.
* mkfs
  * the gen.py script can get the job done for now, but we'd like to see some directory layer integration at a minimum
* fsck
  * Check liveness
  * Find dangling inodes; mark as garbage
  * Collect garbage
  * Identify files as (re)compression targets
    * old modification time; recent access time
* command line options for the FS itself
  * should be able to specify the FDB directory to use, cluster file, ???, compression, ECC
* Write performance
  * We should behave a bit more like a normal filesystem, in that we return from a write immediately, while processing it in the background.
  * Can start the write process as soon as we have 1 write, and use the RTT for a read version to accumulate more adjacent writes from user space.
  * have to implement fsync/fdatasync along with this to maintain safety/correct semantics.

## Sprinkles

* Configurable compression
  * We've just got always-on zstd now. That's not too bad.
  * Like ZFS, should mark what compression has ever been used on the filesystem in the metadata block to ensure connecting processes are able to decode any blocks they'd find.
* Configurable per-block ECC
  * Plenty of opportunities for bit errors (FDB should protect us from erasures); if we could do end-to-end ECC, FDB machines could probably run ECC-less.
* Dokan support
  * My original purpose for this involved being able to run on Windows; even if that's actually gone I'd still like to make it there some day.
* Refactor (somehow?) the code to make it interface-agnostic, so that we can be not only a FUSE FS, but a Samba VFS module, and an LD_PRELOAD'able library, and, and and
