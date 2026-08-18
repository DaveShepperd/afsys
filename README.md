# afsys 2.1

Filesystem I/O for Atari Games and Midway Games West game disks and images. (FYI: in 1995 Atari Games was purchased by Midway so Atari Games became Midway Games West and remained
so until 2003 when Midway Games West closed up shop).

In the early 1990's Atari Games started making games having a hard disk. At the time there was some concern about the longevity of the data on those cheap disks being subjected to
the extremely harsh environments they experienced in the game arcades so I developed a filesystem that kept multiple copies of each file (settable at compile time, but remained 3
on all systems). As it turned out, that was a complete waste of time being that if the drive began having read failues, it didn't much matter whether there were multliple
copies of files since within an ever shortening period of time the drive would just quit working altogether and need replacing. I suppose it meant the unit lasted a few more months
than it would have otherwise, but I doubt any system survived what it was meant to.

>[!NOTE]
>I've been working on a Linux driver for this Atari/MidwayGames filesystem. It can be found in the repo [mgwfs](https://github.com/daveshepperd/mgwfs.git).
>It finally has been updated to be read/write but it does not include all the functions of afsys. Noteably, there's no equivalent to fsck or mkfs. You will have to continue
>to use afsys for those functions.

In any case, after the place closed up shop, I thought it might be interesting to adapt what the game code used in a Linux environment to be able to read/write old game disks.
So around 2003 I wrote this program using bits and pieces from game code. Note, in the game the disk I/O was done using threads and was completely async (it used a QIO system
I cooked up). Under Linux and to make it real simple I thought I could just replicate the QIO subsystem to be single threaded. That works just fine especially since there is
no requirement this standalone tool needed async I/O. It was simply an exercise for me to keep the brain functioning with nothing better to do. Nothing ever came of it. Nobody
has ever asked for such a thing and I just stuffed it away in an archive. Lately there's been some interest in resurrecting some old Atari Games and Midway Games West products
from the early 2000's and I've seen some old game code show up on github and other places, so I thought this tool might come in handy for somebody someday.

I've only ever built and tested this code on an x86 Linux system (64 bit kernel) and a Raspberry Pi5 (32 bit kernel, version 8). Seems to work without incident. I just recently
made edits to allow it to build and run properly on a 64 bit kernel. Previously it needed a -m32 option on gcc.

It is not an interactive tool. What has to be done is either feed commands to it via a -c option (that is now --cmd=x) or run it individually for each file to read or write
(that function has been deleted in version 2.0). The syntax for the commands is a bit obscure. One way to help find out what you might do is to get a listing of the current
disk image in command mode using --lf, edit the result and feed it back via --cmd=x.

Sorry, but it's been too long. I don't remember what all the different command file functions are. I never made any documentation on how to work the tool. Probably it's
best just to use the tool to replace file(s) with more updated ones or to pick them off the filesystem to see what's in them but otherwise leave things alone on the game disk.

Note, there may or may not be a partition table depending on the game. The Partition table, if there is one, is always found in sector 0 on the disk and the game's filesystem
always ignores sector 0. The upshot of this is you always have to refer to the disk (or its image) in a raw mode. I.e. /dev/sdg and not with /dev/sdg1, etc. If a disk image
is made, it too has to start the copy at sector 0 of the disk. I.e. `dd if=/dev/sdg of=disk.img` instead of `dd if=/dev/sdg1 of=disk.img`.

# Beware

I have learned S.F. Rush (and possibly one other game) were shipped with what was probably the Beta version of the filesystem. The header version shows as 1.1 but it's really 1.0.
The details of this is likely the result of hurried production without a clear release cycle as was prevelent at the time. So the version 1.0 filesystem was not actually released, it
much more likley escaped. I have no records of what games shipped with what version of filesystem. The only differences between various filesystem versions are the contents of the
home block. I don't remember if game's boot code checks the filesystem version (probably not; it either will work or it won't; if not, tough Mc Noogies). Due to the difference between
filesystem versions 1.0 and 1.1, it is impossible any game code built to expect version 1.0 will work with any filesystem greater than that. However, it might be possible for game
code built to run with filesystem version 1.1 or greater to work with any filesystem having a higher version number. At least it will boot and sort of run. It is not likely for game
code built to use a higher version of filesystem will work with one of a lower version. Backward compatibility was not something coded for.

I've added an optional parameter to the --init[=n] command line option to let you select a filesystem version to create. The [n] can be 0 through 7 with
the default being 7. In other words, because of the differences, it is impossible for any game built to run with version filesystem 1.0 will work with any
filesystem initialized to versions 1.1 or higher.

# Examples

Since the command structure is so esoteric, I believe the best approach is to always use the command file mechanism and I've enforced that with version 2.0 of this tool
by changing the command lines arguments to limit the options to those only availble via the command line. That is, for the best results, have afsys create a command file
with all the disk's contents already listed in the approprate syntax, edit the resulting command file as necessary, adding or deleting the files/directories as necessary
then feed the edited file back to afsys to have it make the game disk match what is specified in the command file.

To that end, this is probably the simplest method to both get the command file and also to extract all the files off a game disk:

```
rm -rf game_files
mkdir game_files
(cd game_files;afsys --image=<path-to-img> --lf > ../game_files.cmd)
```

Edit `game_files.cmd` and change the line `DEFAULT UNIX=/d0 GAME=/d0 COPIES=1` to `DEFAULT UNIX=. GAME=/d0 COPIES=1`. Run afsys again:

```
(cd game_files;afsys --image=<path-to-img> --cmd=../game_files.cmd --to_unix)
```

You should find all the files and directories present in the game\_files directory.

If you want to write an updated tree back to the game disk, this is what to do using your existing game\_files.cmd file:

```
(cd game_files;afsys --image=<path-to-img> --cmd=../game_files.cmd --to_atari)
```

If for some inexplicable reason you want to create a new game disk image and copy all the game files to the new disk image, this is what to do:

```
(cd game_files;afsys --image=<path-to-img> --cmd=../game_files.cmd --init[=n] --no_partition --to_atari)
```

where the optional '=n' on the init argument selects the version of filesystem, from 0 to 7.

To be more precise about that, to initialize a disk suitable for use by the earliest of Atari games (most notably, the earliest version of San Francisco Rush),
use --init=0. For later versions of S.F.Rush, use init=1. If you have a working disk image of some other game, it would be best to first determine what version
of homeblock the disk has. Use the --lh command option and observe the Home=1.**v**/<i>zz</i> where the **v** is the version (it will always be between 1 and 7)
and the <i>zz</i> is the size of the homeblock in bytes. If the numbers are Home=1.**1**/<i>76</i> that really is version 1.**0** and Home=1.**1**/<i>80</i>
that really is version 1.**1**. For all others, the syntax is Home=1.**v**/<i>zz</i> where **v** is the actual filesystem version. The <i>zz</i> can be ignored.

Note with **San Francisco Rush 2049 Tournament Edition**, you must use \-\-partition instead of \-\-no\_partition when also using \-\-init to preserve
the partition table that game uses.

