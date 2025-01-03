# SynoCommunity CLI File package specific FAQ

The `synocli-file` package provides some file related tools to advanced Linux users:
- [less](https://www.gnu.org/software/less/) <br/> GNU less is a program similar to more, but which allows backward movement in the file as well as forward movement. Also, less does not have to read the entire input file before starting, so with large input files it starts up faster than text editors like vi. Less uses termcap (or terminfo on some systems), so it can run on a variety of terminals. [GPLv3]

- [tree](https://oldmanprogrammer.net/source.php?dir=projects/tree) <br/> Tree is a recursive directory listing command that produces a depth indented listing of files, which is colorized ala dircolors if the LS_COLORS environment variable is set and output is to tty. Tree has been ported and reported to work under the following operating systems: Linux, FreeBSD, OS X, Solaris, HP/UX, Cygwin, HP Nonstop and OS/2. [GPLv2]

- [jdupes](https://github.com/jbruchon/jdupes) <br/> A powerful duplicate file finder and an enhanced fork of fdupes. [MIT]

- [fdupes](https://github.com/adrianlopezroche/fdupes) <br/> FDUPES is a program for identifying or deleting duplicate files residing within specified directories. [MIT]

- [rhash](http://rhash.sourceforge.net/) <br/> RHash (Recursive Hasher) is a console utility for computing and verifying hash sums of files. It [supports](https://sourceforge.net/p/rhash/wiki/HashFunctions/) CRC32, CRC32C, MD4, MD5, SHA1, SHA256, SHA512, SHA3, AICH, ED2K, DC++ TTH, BitTorrent BTIH, Tiger, GOST R 34.11-94, GOST-CRYPTOPRO, RIPEMD-160, HAS-160, EDON-R, and Whirlpool. [MIT]

- [mc](https://midnight-commander.org/) <br/> GNU Midnight Commander is a visual file manager. It\'s a feature rich full-screen text mode application that allows you to copy, move and delete files and whole directory trees, search for files and run commands in the subshell. Internal viewer and editor are included. [GNU GPL]

- [nano](https://www.nano-editor.org/) <br/> nano is a text editor for Unix-like computing systems or operating environments using a command line interface. [GPLv2]

- [micro](https://micro-editor.github.io/) <br/> micro is a modern and intuitive terminal-based text editor. [MIT]

- [rnm](https://neurobin.org/projects/softwares/unix/rnm/) <br/> rnm renames files/directories in bulk. Naming scheme (Name String) can be applied or regex replace can be performed to modify file names on the fly. It uses PCRE2 (revised version of PCRE) regex to provide search (and replace) functionality. [GPLv3]

- [file](http://www.darwinsys.com/file/) <br/> The file command is "a file type guesser", that is, a command-line tool that tells you in words what kind of data a file contains. Unlike most GUI systems, command-line UNIX systems - with this program leading the charge - don't rely on filename extentions to tell you the type of a file, but look at the file's actual contents. This is, of course, more reliable, but requires a bit of I/O. [[license](https://github.com/file/file/blob/master/COPYING)]

- [fzf (fuzzy finder)](https://github.com/junegunn/fzf) <br/> A command-line fuzzy finder. It's an interactive Unix filter for command-line that can be used with any list; files, command history, processes, hostnames, bookmarks, git commits, etc. [MIT]

- [ncdu](https://dev.yorhel.nl/ncdu) <br/> Ncdu is a disk usage analyzer with an ncurses interface. It is designed to find space hogs on a remote server where you don't have an entire graphical setup available, but it is a useful tool even on regular desktop systems. [MIT]

- [detox](http://detox.sourceforge.net/) <br/> Detox is a utility designed to clean up filenames. It replaces difficult to work with characters, such as spaces, with standard equivalents. It will also clean up filenames with UTF-8 or Latin-1 (or CP-1252) characters in them. [BSD]

- [rmlint](https://rmlint.readthedocs.io/en/latest/) <br/> rmlint finds space waste and other broken things on your filesystem and offers to remove it. [GPLv3]

- [ripgrep](https://github.com/BurntSushi/ripgrep) <br/> `rg` is a line-oriented search tool that recursively searches your current directory for a 
regex pattern. [public domain/Unlicense]

- [zstd](https://facebook.github.io/zstd/) <br/> Zstandard (`zstd`) is a fast compression algorithm, providing high compression ratios. It also offers a special mode for small data, called dictionary compression. [GPLv2/BSD]

- [lzip/plizp](http://lzip.nongnu.org/plzip.html) <br/> Lzip is a lossless data compressor with a user interface similar to the one of gzip or bzip2. Lzip uses a simplified form of the 'Lempel-Ziv-Markov chain-Algorithm' (LZMA) stream format, chosen to maximize safety and interoperability. <br/> Plzip is a massively parallel (multi-threaded) implementation of lzip, fully compatible with lzip 1.4 or newer. [GPLv2]

- [pixz](https://github.com/vasi/pixz) <br/> Pixz (pronounced pixie) is a parallel, indexing version of `xz`. [[2-Clause BSD](https://github.com/vasi/pixz?tab=BSD-2-Clause-1-ov-file#readme)]

- [fd (fd-file)](https://github.com/sharkdp/fd) <br/> fd is a program to find entries in your filesystem. It is a simple, fast and user-friendly alternative to find. While it does not aim to support all of find's powerful functionality, it provides sensible (opinionated) defaults for a majority of use cases. [Apache 2/MIT]

- [mg - Micro (GNU) emacs-like text editor](https://man.troglobit.com/man1/mg.1.html) <br/> `mg` is intended to be a small, fast, and portable editor for people who can't (or don't want to) run emacs for one reason or another, or are not familiar with the vi(1) editor. It is compatible with emacs because there shouldn't be any reason to learn more editor types than emacs or vi.  [public domain]

- [bat](https://github.com/sharkdp/bat) <br/> A cat(1) clone with wings. [MIT or Apache 2.0]

- [eza](https://eza.rocks/) (replacement for [exa](https://the.exa.website/))<br/> A modern replacement for `ls`. [MIT]

- [lsd](https://github.com/lsd-rs/lsd/) (LSDeluxe)<br/> The next gen `ls` command. [Apache 2.0]

- [jupp](http://www.mirbsd.org/jupp.htm) <br/> Text editor jupp comes with the editor flavours known from joe, specifically, jmacs, joe, jpico, jstar, and rjoe. [GPLv1]

- [nnn](https://github.com/jarun/nnn) <br/> nnn (n³) is a full-featured terminal file manager. [2-clause BSD]

- [iconv](https://linux.die.net/man/1/iconv) <br/> Convert encoding of given files from one encoding to another. [GPL]

- [dos2unix](https://waterlan.home.xs4all.nl/dos2unix.html) <br/> Convert text files with DOS or Mac line breaks to Unix line breaks and vice versa. [FreeBSD style]

- [xstow](https://github.com/majorkingleo/xstow#readme) <br/> XStow is a replacement of GNU Stow written in C++. It supports all features of Stow with some extensions. [GPLv2]

- [patch](https://savannah.gnu.org/projects/patch/) <br/> Patch takes a patch file containing a difference listing produced by the diff program and applies those differences to one or more original files, producing patched versions. [GPLv3+]

---

As **requirement**, [enable SSH service](FAQ-ssh) to gain access to your
system.
