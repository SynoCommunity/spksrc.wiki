# SynoCommunity CLI File package specific FAQ

## NOTE: This package is work in progress and not released yet!

This package provides some file related tools to advanced Linux users:
- [less](https://www.gnu.org/software/less/) <br> GNU less is a program similar to more, but which allows backward movement in the file as well as forward movement. Also, less does not have to read the entire input file before starting, so with large input files it starts up faster than text editors like vi. Less uses termcap (or terminfo on some systems), so it can run on a variety of terminals. [GPLv3]
- [tree](http://mama.indstate.edu/users/ice/tree/) <br> Tree is a recursive directory listing command that produces a depth indented listing of files, which is colorized ala dircolors if the LS_COLORS environment variable is set and output is to tty. Tree has been ported and reported to work under the following operating systems: Linux, FreeBSD, OS X, Solaris, HP/UX, Cygwin, HP Nonstop and OS/2. [GPLv2]
- [jdupes](https://github.com/jbruchon/jdupes) <br> A powerful duplicate file finder and an enhanced fork of fdupes. [MIT]
- [rhash](http://rhash.sourceforge.net/) <br> RHash (Recursive Hasher) is a console utility for computing and verifying hash sums of files. It supports CRC32, CRC32C, MD4, MD5, SHA1, SHA256, SHA512, SHA3, AICH, ED2K, DC++ TTH, BitTorrent BTIH, Tiger, GOST R 34.11-94, RIPEMD-160, HAS-160, EDON-R, and Whirlpool. [MIT]
- [mc](http://www.midnight-commander.org) <br> GNU Midnight Commander is a visual file manager. It\'s a feature rich full-screen text mode application that allows you to copy, move and delete files and whole directory trees, search for files and run commands in the subshell. Internal viewer and editor are included. [GNU GPL]
- [nano](http://www.nano-editor.org) <br> nano is a text editor for Unix-like computing systems or operating environments using a command line interface. [GPLv2]
- [rnm](https://neurobin.org/projects/softwares/unix/rnm/) <br> rnm renames files/directories in bulk. Naming scheme (Name String) can be applied or regex replace can be performed to modify file names on the fly. It uses PCRE2 (revised version of PCRE) regex to provide search (and replace) functionality. [GPLv3]
- [file](http://www.darwinsys.com/file/) <br> The file command is "a file type guesser", that is, a command-line tool that tells you in words what kind of data a file contains. Unlike most GUI systems, command-line UNIX systems - with this program leading the charge - don't rely on filename extentions to tell you the type of a file, but look at the file's actual contents. This is, of course, more reliable, but requires a bit of I/O. [[licence](https://github.com/file/file/blob/master/COPYING)]

As requirement, [enable SSH service](FAQ-ssh) to gain access to your
system.
