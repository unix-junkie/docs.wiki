# DOS

[Parent Directory](../README.md)

## Installation

### DOSBox

MS-DOS 6.22 can see no more than 1026 cylinders, which is roughly **504 MB**
with 16 heads (C/H/S = 1024/16/63) and **8032.5 MB** with 255 heads
(C/H/S = 1024/255/63). Sector size is assumed to be 512 bytes.

A disk image file of 504 MB (with 16 "heads") can be created using the `bximage`
utility from `bochs`. A disk image with 255 "heads" can be created using `dd`:

```bash
dd if=/dev/zero of=path/to/hdd.img bs=512 count=16450560
```

Don't forget to make the image file _sparse_:

```bash
fallocate -d path/to/hdd.img
```

MS-DOS can be installed using the following `[autoexec]` section in `dosbox.conf`:

```ini
[autoexec]
@echo off
imgmount 2 path/to/hdd.img -t hdd -fs none -size 512,63,255,1024

rem Install MS-DOS 6.22, Ctrl+F4 to swap floppy images.
boot path/to/disk01.img path/to/disk02.img path/to/disk03.img
```

Once MS-DOS is installed, be sure to update the boot command arguments:

```ini
[autoexec]
@echo off
imgmount 2 path/to/hdd.img -t hdd -fs none -size 512,63,255,1024

cls
boot -l c
```

If extra partitions (D:, E:, F:) are created in the above 8 GB disk (using DOS
`fdisk`), MS-DOS may run into a "divide overflow" error on the next boot.

If MS-DOS setup is re-run from the floppy disks, these drives can be formatted,
and MS-DOS reinstalled. A run of `scandisk` will be required.

An image file may be later mounted as a loop device:

```bash
sudo mount -t vfat -o loop,offset=32256,uid=...,gid=... path/to/hdd.img mountpoint/
```

A reasonable `config.sys` might look like this:

```
DEVICE=C:\DOS\himem.sys /testmem:off /verbose
DOS=high,umb
DEVICE=C:\DOS\EMM386.EXE min=0 noems novcpi verbose highscan I=B000-B7FF X=C800-C9FF

BUFFERS=15,0
FILES=30
FCBS=4,0
SWITCHES=/F
LASTDRIVE=Z

DEVICEHIGH /L:1,12048 =C:\DOS\SETVER.EXE
COUNTRY=007,,C:\DOS\COUNTRY.SYS
DEVICEHIGH /L:1,15792 =C:\DOS\DISPLAY.SYS CON=(EGA,,1)
INSTALLHIGH=C:\DOS\NLSFUNC.EXE C:\DOS\COUNTRY.SYS

DEVICEHIGH /L:1,5888 =C:\DOS\RAMDRIVE.SYS 8192 512 1024 /E
DEVICEHIGH /L:1,9072 =C:\DOS\ANSI.SYS
```

An initial `autoexec.bat`:

```bat
@echo off

PROMPT $p$g
PATH C:\DOS
SET TEMP=c:\tmp

LH /L:0;2,45456 /S C:\DOS\SMARTDRV.EXE /X

MODE CON CODEPAGE PREPARE=((866) C:\DOS\EGA.CPI)
CHCP 866
LH /L:2,16208 KEYB RU,,C:\DOS\KEYBOARD.SYS

LOADHIGH c:\dos\doskey /insert
```

## DOS memory explained

 * [From 0 to 1 MB in DOS](https://blogsystem5.substack.com/p/from-0-to-1-mb-in-dos)
 * [Beyond the 1 MB barrier in DOS](https://blogsystem5.substack.com/p/beyond-the-1-mb-barrier-in-dos)
 * [DOS memory management](https://www.vogonswiki.com/index.php/DOS_memory_management)

## `EMM386.EXE`

 * [Файл EMM386.EXE](https://citforum.ru/operating_systems/msdos/H149.shtml)
 * [Setting Up an "EMS" Configuration with EMM386](https://www.invisiblesoft.com/invlan/support_yesems.html)
 * [Setting Up a "No EMS" Configuration with EMM386](https://www.invisiblesoft.com/invlan/support_noems.html)
 * [The Importance of EMM386](https://www.os2museum.com/wp/the-importance-of-emm386/)

## Virtual 8086 mode

Virtual 8086 mode is a sub-mode of Protected mode. In short, Virtual 8086 mode
is whereby the CPU (in protected mode) is running an "Emulated" 16bit Real Mode
machine.

 * [Virtual 8086 mode](https://en.wikipedia.org/wiki/Virtual_8086_mode)
 * [Virtual 8086 Mode](https://wiki.osdev.org/Virtual_8086_Mode)

## DOS extenders

 * [DOS/4GW and Protected Mode](https://pikuma.com/blog/what-is-dos4gw-protected-mode)

## Programming

 * [Running GNU on DOS with DJGPP](https://blogsystem5.substack.com/p/running-gnu-on-dos-with-djgpp)
