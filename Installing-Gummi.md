Gummi is available in several ways. If you are an end-user, you will likely be interested in the installation instructions under the [first section](https://github.com/alexandervdm/gummi/wiki/Installing-Gummi#install-for-your-platform). If you are a developer, or you want to run the latest development code - you can also compile Gummi from source. 

## Install for your platform

Gummi was packaged for the following platforms:

[[images/distro-ubuntu.png]] **Ubuntu:** [Official repository](https://packages.ubuntu.com/search?keywords=gummi)

[[images/distro-debian.png]] **Debian:** [Official repository](https://packages.qa.debian.org/g/gummi.html)

[[images/distro-fedora.png]] **Fedora:** [Official repository](https://apps.fedoraproject.org/packages/gummi/overview/)

[[images/distro-opensuse.png]] **OpenSUSE:** [Official repository](http://software.opensuse.org/package/gummi)

[[images/distro-gentoo.png]] **Gentoo:** [Portage entry](https://packages.gentoo.org/package/app-editors/gummi)

[[images/distro-arch.png]] **Arch:** [Community repository](https://www.archlinux.org/packages/community/i686/gummi/)

![](http://shadowice.org/~flocke/images/linux/distro-exherbo.png) **Exherbo:** [Third party repository (flocke)](https://git.exherbo.org/summer/packages/app-editors/gummi/index.html)

[[images/distro-slackware.png]] **Slackware:** [SlackBuilds repository](http://slackbuilds.org/repository/14.1/office/gummi/?search=gummi)

[[images/pkgsrc.png]] **Pkgsrc:** [Package entry](http://cdn.netbsd.org/pub/pkgsrc/current/pkgsrc/editors/gummi/README.html)

[[images/ms-windows.png]] **Windows:** [See here](https://github.com/alexandervdm/gummi/wiki/Gummi-for-Windows)

Big thanks to all packagers!

## Compile from source 

Compiling Gummi is a multi-step process that allows you to run the latest (untested) development code. This procedure is aimed at advanced users and developers. The instructions below are aimed at Ubuntu/Debian environments but should translate to your platform without issues:

1) Install development tools:

| Debian/Ubuntu  | Fedora / RHEL |
| ---------------| --------------|
| apt-get install git intltool libglib2.0-dev libgtk2.0-dev libgtksourceview2.0-dev libpoppler-glib-dev libgtkspell-dev  | dnf install git intltool glib2-devel gtk2-devel gtksourceview2-devel poppler-glib-devel gtkspell-devel |

2) Retrieve Gummi sourcecode
> git clone https://github.com/alexandervdm/gummi.git

3) Configure Gummi build environment

> cd gummi

> ./autogen.sh --prefix=/usr

> ./configure --prefix=/usr

4) Compile Gummi

> make

5) Install Gummi

> make install

Note: I do not recommend installing software outside of your package manager. You can also compile the Gummi sourcecode and use the resulting binary without installing by using the development Makefile. Run the following command to use this alternative procedure:

> cd src && make && ./gummi 


