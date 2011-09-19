## Windows

If you are running Windows, you can download a pre-compiled version of Overviewer on [the downloads page][downloads]. Both 32 and 64 bit versions are available. (For 32 bit, you may need to install the [VC++ 2008][2008-32] and [VC++ 2010][2010-32] redistributables. For 64 bit, you'll want these instead: [VC++ 2008][2008-64] and [VC++ 2010][2010-64].)

 [downloads]: https://github.com/overviewer/Minecraft-Overviewer/downloads
 [2008-32]: http://www.microsoft.com/downloads/en/details.aspx?FamilyID=9b2da534-3e03-4391-8a4d-074b9f2bc1bf
 [2010-32]: http://www.microsoft.com/downloads/en/details.aspx?familyid=a7b7a05e-6de6-4d3a-a423-37bf0912db84
 [2008-64]: http://www.microsoft.com/downloads/en/details.aspx?familyid=bd2a6171-e2d6-4230-b809-9a8d7548c1b6
 [2010-64]: http://www.microsoft.com/download/en/details.aspx?id=14632

## Debian / Ubuntu

Debian and Ubuntu users can use the Overviewer.org APT repository to install Overviewer. To do this, add the following to `/etc/apt/sources.list`:

    deb http://overviewer.org/debian ./

Then, run `apt-get update` and `apt-get install minecraft-overviewer` to install.

## CentOS

CentOS 5 uses an older version of Python, and Overviewer does not run out-of-the-box on CentOS. See the [[CentOS 5 Install]] guide for instructions for this system.

## Installing from Source

For other systems, such as MacOS X, you will need to download the source and compile it yourself. You can download a source tarball directly [here][tarball], or you can clone the git repository directly:

    git clone git://github.com/overviewer/Minecraft-Overviewer.git

To compile, see [[Build Instructions]].

 [tarball]: https://github.com/overviewer/Minecraft-Overviewer/tarball/master
