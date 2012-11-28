## Installing dependencies

### Ubuntu


First of all, let's install missing dependancies if necessary :

```bash
apt-get installunzip zlib1g g++ perl libncurses5-dev wget cmake make openssl patch
```

If you don't have Apache and PHP, install the following packages too :
```bash
apt-get install apache2 php libapache2-mod-php5
```

Then, go to the "The main thing" part, hereunder on this page, for the rest of the installation.

### Windows

If not already done, download Cygwin from http://cygwin.com/setup.exe and run it.

Check "Install from Internet".
On Choose Download Site(s) page, select a distro mirror.
Click "Next" until the end of the process, without adding any additional package for the moment.

Now we're going to relaunch Cygwin, but this time we will indicate to him an extra mirror address, in order to get packages that default mirrors don't have. To do so, launch Cygwin the following way from your cmd.exe shell :
```bash
/path/to/cygwin/bin/cygstart -- /path/to/setup.exe -K http://cygwinports.org/ports.gpg
```

On the "Choose Download Site(s)" screen, choose some server in the list, then enter ftp://ftp.cygwinports.org/pub/cygwinports in the "User URL" field and press Add (making sure that both are highlighted). Click on "Next".

On the "Select packages" screen, add the following ones (leave the default ones checked) :
```
unzip
zlib
mingw-zlib1
gcc-g++
perl
libncurses-devel
wget
cmake
make
libopenssl100
patch
```

Then, go to the "The main thing" part, hereunder on this page, for the rest of the installation.

Finally, on the Windows side, install or launch Wamp Server.

## The main thing


Now, let's download squt (along with MyParse, our MySQL parser) from GitHub in the folder of your choice, say /usr/src (we'll assume that you use this path in the following steps), then let's unzip them and remove the original zips :

```bash
cd /usr/src
wget --no-check-certificate https://github.com/ducksmanager/squt/zipball/master -O squt.zip
unzip squt.zip
mv ducksmanager-squt* squt
rm squt.zip
cd squt/parser
wget --no-check-certificate https://github.com/ducksmanager/DBIx-MyParse/zipball/master -O myparse.zip
unzip myparse.zip
mv ducksmanager-DBIx*/* DBIx-MyParse-0.88
rm -r myparse.zip ducksmanager-DBIx*
```


squt uses MySQL's source code to parse queries. That's why we now need to download MySQL 5.0.45's tgz (once again, I personally use /usr/src), then extract it and remove the original tgz:

```bash
cd /usr/src
wget http://downloads.mysql.com/archives/mysql-5.0/mysql-5.0.45.tar.gz
tar xvzf mysql-5.0.45.tar.gz
rm mysql-5.0.45.tar.gz
```


<!--- 
(This part has been adapted from the README of Philip Stoev's MyParse) -->
<!--- 
Download MyParse (a Perl module used by squt to parse MySQL queries) from Sourceforge. Pick up your favorite mirror from the project download page on Sourceforge (http://sourceforge.net/projects/myparse/files/latest/download). Here's an example :

```bash
wget http://downloads.sourceforge.net/project/myparse/myparse/latest/DBIx-MyParse-0.88.tar.gz?r=http%3A%2F%2Fsourceforge.net%2Fprojects%2Fmyparse%2Ffiles%2Flatest%2Fdownload&ts=1350499956&use_mirror=voxel
tar xvzf DBIx*
rm DBIx-MyParse-0.88.tar.gz*
```


 -->
In order to make MyParse (the Perl module that will parse your MySQL queries) work, we need to patch the MySQL source :

```bash
cd /usr/src/mysql-5.0.45
cat /usr/src/squt/parser/DBIx-MyParse-0.88/mysql.patch | patch -p1
```


Now, let's build MySQL from our patched source (now is the time to take a cup of coffee : it can take a while) :

```bash
cd /usr/src/mysql-5.0.45
./configure --with-embedded-server --enable-shared
make
```

To complete our work with the compilation of MySQL we need to make the MySQL be shared :
```bash
cd /usr/src/mysql-5.0.45
cd sql/share
make install
```

All right, now we need to install our parser friend MyParse. Here we go :

```bash
cd /usr/src/squt/parser/DBIx-MyParse-0.88/
perl Makefile.PL
```

Here MyParse asks you where is the MySQL source located. If you chose the same path as me (/usr/src/mysql-5.0.45), just hit Enter.
We're nearly there ! Let's install MyParse :

```bash
make install
mkdir /tmp/myparse
mkdir /tmp/myparse/test
make test
```

Done ? No error ? Then we're ready to go ! 



## Configuring squt

The only thing to configure is the way PHP will get the parsing information from the Perl parser. This is in the [front-end/config.php](../blob/master/front-end/config.php) file.



## Known issues

### Bug with Cygwin, Windows 8 and the LANG environment variable

On Windows 8 Developer Preview, there may be an issue on make. To prevent it, change the LANG environment variable before running make :

```bash
SET LANG=fr_FR.UTF-8
```

### Compilation error with unvis.c

If you get this error when make-ing mysql :
```bash
np/unvis.c:81: error: parse error before "int"
np/unvis.c:86: error: parse error before '{' token
```

Commenting the lines
```c
ifdef __warn_references
__warn_references(unvis,
    "warning: reference to compatibility unvis(); include <vis.h> for correct reference")
\#endif
```
in /usr/src/mysql-5.0.45/cmd-line-utils/libedit/np/unvis.c (lines 59-62)
seems to fix the issue.