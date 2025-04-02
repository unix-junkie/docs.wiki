# Windows

[Parent Directory](../README.md)

## 3.x

### Installation

 * [Install & Configure MS-DOS 6.22 & Windows 3.1 using Oracle VirtualBox](https://socket3.wordpress.com/2016/08/25/install-configure-ms-dos-6-22-and-windows-3-1-using-oracle-virtualbox/)
 * [Running Windows 3.1 Enhanced mode on FreeDOS](https://danielectra.github.io/blog/windows-31-on-freedos)

### Drivers

#### Video

 * VESA
   * There's an official SVGA driver released by Microsoft. It's already included
     with Windows 3.11 and WFW 3.11. The driver supports resolutions up to **1024x768x256**.
     There's a patch by [_Japheth_](https://www.japheth.de) which allows the driver
     to support VESA modes.\
     Links:
     * [Generic SVGA Driver (Windows 3.1)](https://winworldpc.com/product/generic-svga-driver-/generic-svga-driver-windows-31)
     * [Windows 3.1x 256-color VESA/VBE Compatible Driver](https://bearwindows.zcm.com.au/win31x.htm#2)
     * [SVGA - official driver - Win3x.Org](http://www.win3x.org/win3board/viewtopic.php?t=18031)
     * [Windows 3.x Resources - Download Files](https://web.archive.org/web/20080705173905/http://oldfiles.org.uk/powerload/win3x.htm)
     * [japheth.de/dwnload1.html](https://www.japheth.de/dwnload1.html)
     * [VESA patch (Windows 3.1x) - Win3x.Org](http://www.win3x.org/win3board/viewtopic.php?t=5408)
   * There's a [Modern Generic SVGA driver for Windows 3.1](https://github.com/PluMGMK/vbesvga.drv)
   * Michal Necasek from _OS/2 Museum_ started working on a
     [Windows 3.x display driver](https://web.archive.org/web/20250108093704/https://www.os2museum.com/wp/antique-display-driving/),
     but [stopped his work](https://web.archive.org/web/20250104202206/https://www.os2museum.com/wp/windows-3-x-vddvga/)
     after a short while.
 * Matrox
   * [Matrox Downloads](https://dosdays.co.uk/topics/Manufacturers/matrox_downloads.php)
 * S3
   * [S3 Downloads](https://www.dosdays.co.uk/topics/Manufacturers/s3_downloads.php)
   * [S3 Vision 864, Trio64, Trio3D, Virge, Savage4 & Savage3D](http://www.win3x.org/win3board/viewtopic.php?t=289)

#### Mouse

 * [VirtualBox Mouse Driver for Windows 3.x](https://git.javispedro.com/cgit/vbmouse.git/tree/)
 * [VBADOS, a set of TSR utilities to be used inside MS-DOS virtual machines (and Windows 3.x)](https://git.javispedro.com/cgit/vbados.git/about/)
 * [VMware mouse driver for Windows 3.1](https://github.com/NattyNarwhal/vmwmouse)

### Software

 * [Windows 3.1x Software](http://gaby.de/win3x/esoft.htm)
 * Win32s
     * [Win32s](https://winworldpc.com/product/win32s/)
     * [The Win32s compatibility list](http://stephan.win31.de/w32slist.htm)
 * [Port of putty 0.76 to Windows 3.1+Win32s](https://github.com/Toyoyo/putty-win32s)
 * [Windows Resource Kit for Windows 3.1](https://socket3.wordpress.com/2016/10/08/ebay-purchase-2-windows-resource-kit-for-windows-3-1/)
 * [Microsoft Configuration Specialist 2.1](https://socket3.wordpress.com/2017/09/12/microsoft-configuration-specialist-2-1/)

### Other

 * [Inside Windows 3](https://www.xtof.info/inside-windows3.html)

## 9.x

### Installation

#### Partition alignment

##### General notes on disk partitioning

 * [What does FAT reserve clusters for?](https://superuser.com/questions/1329103)
 * [Western Digital Green drive from 512 byte sectors (jumpered) to 4k byte sectors (removal of jumper)](https://superuser.com/questions/291978)
 * [6. Disk geometry, partitions and `overlap'](https://aeb.win.tue.nl/linux/Large-Disk-6.html)

##### SSD disks

 * [Why should I align SSD with offset of 128 sector when sectors per track is 63?](https://superuser.com/questions/659231)
 * [Planning to install SSD in my Windows 98 machine. Help, advice, suggestions, etc.?](https://www.vogons.org/viewtopic.php?f=46&t=72792)
 * [Pre-aligning a partition for use on an SSD](https://wp.xin.at/archives/1449)

#### General notes

 * [Install & Configure Windows 98 Using Oracle VirtualBox](https://socket3.wordpress.com/2018/10/28/install-configure-windows-98-using-oracle-virtualbox/)
 * [Install & Configure Windows 95 Using Oracle VirtualBox](https://socket3.wordpress.com/2016/09/06/install-configure-windows-95-using-oracle-virtualbox/)
 * [Установка Windows 98 на современный ПК](https://web.archive.org/web/20240308050509/https://habr.com/ru/articles/520448/)
 * [Автоматизация установки Windows 98](https://sergeytroshin.ru/articles/windows-98-unattended/)

### Drivers

#### CPU

 * [Patch for Windows 9x to fix CPU issues](https://github.com/JHRobotics/patcher9x)

#### Video

 * [Windows 9x Video Minidriver HD+](https://www.os2museum.com/wp/windows-9x-video-minidriver-hd/) ([binary](https://www.os2museum.com/files/boxv9x.img), [source](https://www.os2museum.com/hg/boxv9x/))
 * [Universal VBE Video Display Driver (for Windows 9x Architecture)](https://bearwindows.zcm.com.au/vbe9x.htm)
 * [Virtual Display driver for Windows 95/98/Me](https://github.com/JHRobotics/vmdisp9x)
 * [SW and HW accelerated GPU driver for Windows 9x Virtual Machines](https://github.com/JHRobotics/softgpu)
 * [1366x768 on Win98 VM in VirtualBox](https://www.reddit.com/r/windows98/comments/hjufiu/1366x768_on_win98_vm_in_virtualbox/)

#### Yamaha YMF 7x4

 * [Yamaha YMF7x4 Guide](https://www.vogons.org/viewtopic.php?t=48133)
 * [Sensaura on Yamaha YMF 7x4 cards](https://www.vogons.org/viewtopic.php?f=62&t=73837)
 * [No sound using Yamaha YMF744/754 VXD drivers under Windows 98SE](https://www.vogons.org/viewtopic.php?t=77771)
 * [Problems with a YMF754 inside a Toshiba Tecra 8200](https://www.vogons.org/viewtopic.php?t=74748)

### Software

#### PowerToys

 * [Using Windows 95 PowerToys](https://socket3.wordpress.com/2016/10/22/using-windows-95-powertoys/)
 * [Using Windows 95 Kernel PowerToys](https://socket3.wordpress.com/2016/10/24/using-windows-95-kernel-powertoys/)

#### Microsoft Layer for Unicode

 * [Microsoft Layer for Unicode](https://en.wikipedia.org/wiki/Microsoft_Layer_for_Unicode)
 * [Why/how MSLU came to be, and more](https://web.archive.org/web/20110522102601/http://blogs.msdn.com/b/michkap/archive/2005/02/12/371650.aspx)

#### Python

The last version to officially support Windows 9x is [2.5.4](https://www.python.org/downloads/release/python-254/).
Versions 2.5.5 and 2.5.6, released in 2010 and 2011, contain additional security
fixes, but no binary builds were produced.

_wxPython_ provides binary builds that target Python 2.5:

 * [2.8.11.0](https://sourceforge.net/projects/wxpython/files/wxPython/2.8.11.0/) (separate Unicode and ANSI builds)
     * The Win32 version of wxPython is distributed as a set of standard
       self-installing executables. This allows you the convenience of using the
       Start Menu and Add/Remove Programs just like any other Windows software.\
       \
       There are two versions of wxPython for each of the supported Python
       versions on Win32. They are nearly identical, except one of them has been
       compiled with support for the Unicode version of the platform APIs.
       Unless you've been told differently, you probably want to get the Unicode
       build of wxPython. Although they are not natively Unicode like NT-based
       systems, the Unicode build of wxPython will also mostly work on Windows
       98/Me systems using a Microsoft hack called
       [MSLU](https://en.wikipedia.org/wiki/Microsoft_Layer_for_Unicode) (or
       `unicows.dll`) that translates unicode API calls to ansi API calls.
       However the coverage of the API is not complete so there are some
       difficult bugs lurking in there, so the best thing to do is to upgrade
       your machines if possible, otherwise Windows 98/Me users may want to try
       the ANSI build instead.
 * [2.9.1.1](https://sourceforge.net/projects/wxpython/files/wxPython/2.9.1.1/)

### Other

 * [Reproducing the printer hack of Windows 95](https://dpolakovic.space/blogs/windows-95-printer-hack)
 * [Designing Windows 95’s User Interface](https://socket3.wordpress.com/2018/02/03/designing-windows-95s-user-interface/)

## Activation

 * Windows XP
     * [Inside Windows Product Activation](https://www.licenturion.com/xp/fully-licensed-wpa.txt) ([see also](https://www.licenturion.com/xp/)) 
     * [Universal MS Key Toolkit](https://github.com/UMSKT/UMSKT) 
     * [Windows XP Confirmation ID Keygen](https://github.com/Endermanch/XPConfirmationIDKeygen)
     * [Windows XP Keygen](https://github.com/Endermanch/XPKeygen) 
     * [Windows XP keygen](https://github.com/TheMCHK/WindowsXPKg)
     * [Windows XP web activation is finally dead...](https://www.reddit.com/r/windowsxp/comments/wwjy5j/windows_xp_web_activation_is_finally_dead/) (also [here](https://old.reddit.com/r/windowsxp/comments/wwjy5j/windows_xp_web_activation_is_finally_dead/))
 * Windows 10
     * [Keyhole](https://massgrave.dev/blog/keyhole)

## Update

 * [Windows 2000 updates](https://i430vx.net/files/Win2k/Get%20working%20winupdate/)
 * [Legacy Update](https://legacyupdate.net) (Windows 2000 onwards)\
   [![Get Windows Update Working on Old Windows Versions! - Legacy Update Demo](https://img.youtube.com/vi/5faA4ph4Fo8/0.jpg)](https://www.youtube.com/watch?v=5faA4ph4Fo8)
 * [Update Windows 2000, XP and Vista the Easy Way: Using a WSUS Server\
   ![Update Windows 2000, XP and Vista the Easy Way: Using a WSUS Server!](https://img.youtube.com/vi/vdIVMwV9MCk/0.jpg)](https://www.youtube.com/watch?v=vdIVMwV9MCk)
 * [Windows Update Restored](https://windowsupdaterestored.com)\
   [![Getting Windows Update To Work on Windows 9x!](https://img.youtube.com/vi/xbeqLmSVqvs/0.jpg)](https://www.youtube.com/watch?v=xbeqLmSVqvs)

## Defender

 * [Windows Defender is enough, if you harden it](https://0ut3r.space/2022/03/06/windows-defender/)
