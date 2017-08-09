The GIN command line client is available for [Windows](#windows), [macOS](#macos), and [Linux](#linux).

Latest version downloads:
- [Windows][windl] (includes all dependencies)
- [macOS][macdl]
- [Linux][linuxdl]
- [deb package][debdl] (includes all dependencies)

Looking for older versions? [Complete list of downloads](https://web.gin.g-node.org/G-Node/gin-cli-releases).

NOTE: *Older versions are kept for archival purposes and are not supported. Incompatibilities between server and client changes could lead to unpredictable behaviour.*

Which do I need?
----------------

The [GIN service](https://github.com/G-Node/gin) is essentially a git server which also works as a git annex remote.
The GIN command line client works partially as a wrapper for git and git annex commands.
Therefore, it depends on git and git annex.
For operating systems and distributions which don't provide straightforward installation of git annex, we provide bundled packages to make installation straightforward.

See the corresponding section for each OS for details.


Windows
-------

For Windows, we provide a bundled package that includes everything required to run the client.

To use it:
- Download the [zip file][windl]
- Extract it anywhere on your hard drive (e.g., C:\gin)
- Navigate to the gin directory and double click `gin-shell.bat`

This will present you with a command prompt that is ready to use the client.
Type `gin --help` and `gin cmdhelp` to see the available commands and their description.

### Download links
- [Download Windows package][windl]

[windl]: https://web.gin.g-node.org/G-Node/gin-cli-releases/raw/master/gin-cli-latest-windows-386.zip


macOS
-----

On macOS, git annex is available for download from the [git annex website](https://git-annex.branchable.com/install/OSX/).
Alternatively, it can be installed using [Homebrew](https://git-annex.branchable.com/install/OSX/Homebrew/) using `brew install git-annex`.

Once you've installed git annex, simply download the [gin client for macOS][macdl], extract the archive, and put the file named `gin` in a location that's included in your `$PATH`.

*An installable package will be available soon.*

Type `gin --help` and `gin cmdhelp` to see the available commands and their description.

### Download links
- [Download macOS binary][macdl]

[macdl]: https://web.gin.g-node.org/G-Node/gin-cli-releases/raw/master/gin-cli-latest-macos-amd64.tar.gz

Linux
-----

If your distribution's repositories provide git annex, you may download the [gin client for Linux][linuxdl], extract the archive, and put the file named `gin` in a location that's included in your `$PATH`.

If your distribution does not provide git annex, you can [download and install](https://git-annex.branchable.com/install/) it manually.

For Debian based distributions, we provide a bundled [deb file][debdl] which includes git annex and can be installed and used directly.

*An RPM package will be available soon.*

Type `gin --help` and `gin cmdhelp` to see the available commands and their description.

### Download links
- [Download Linux binary][linuxdl]
- [Download deb package][debdl]

[linuxdl]: https://web.gin.g-node.org/G-Node/gin-cli-releases/raw/master/gin-cli-latest-linux-amd64.tar.gz
[debdl]: https://web.gin.g-node.org/G-Node/gin-cli-releases/raw/master/gin-cli-latest.deb


Compiling from source
---------------------

The GIN client is written in Go. It requires Go 1.8 or above installed.

To build gin-cli and all its dependencies, simply run
```
go get -v github.com/G-Node/gin-cli
```

Once the `get` completes, you should find the `gin-cli` (or `gin-cli.exe`) executable  inside `$GOPATH/bin/` (`$HOME/go/bin/` on Unix and `%USERPROFILE%/go/bin/` on Windows).
Note that pre-built packages rename the executable to `gin`, so documentation, help text, and tutorials use `gin` instead of `gin-cli`.
