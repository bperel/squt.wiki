## Installing dependencies

### Debian/Ubuntu


First of all, let's install missing dependancies if necessary :

```bash
apt-get install git unzip zlib1g g++ perl libncurses5-dev wget cmake make openssl patch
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
<path to cygwin>/bin/cygstart -- <path to cygwin>/setup.exe -K http://cygwinports.org/ports.gpg
```

On the "Choose Download Site(s)" screen, choose some server in the list (for instance ftp://cygwin.mirrors.pair.com), then enter ftp://ftp.cygwinports.org/pub/cygwinports in the "User URL" field and press Add (make sure that the two server names are highlighted). Click on "Next".

On the "Select packages" screen, add the following ones from the "Search" input field (leave the default ones checked ; if several versions of the packages are proposed, check the most recent one) :
```
git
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

## The main thing


Now, let's clone squt and its submodules from GitHub in a directory, say /usr/src (we'll assume that you use this path in the following steps) :

```bash
cd /usr/src
git clone --recursive --progress -v  "git://github.com/ducksmanager/squt.git"
```


squt uses MySQL's source code to parse queries. That's why we now need to download MySQL 5.0.45's tgz (once again, I personally use /usr/src ; and yes, 5.0.45 is the only MySQL version supported by the parser for now), then extract it and remove the original tgz:

```bash
cd /usr/src
wget http://downloads.mysql.com/archives/mysql-5.0/mysql-5.0.45.tar.gz
tar xvzf mysql-5.0.45.tar.gz
rm mysql-5.0.45.tar.gz
```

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

Done ? No error ? All is left to do is configuring squt ! It will be quick.


## Configuring Apache

### Debian/Ubuntu

Edit httpd.conf or apache.conf, and add the following at the end of the file :

```
Alias /squt "/usr/src/squt/" 
<Directory "/usr/src/squt/">
    Options Indexes FollowSymLinks MultiViews
    AllowOverride all
        Order Allow,Deny
             Allow from all
</Directory>
```

Then restart apache :

```
/etc/init.d/apache2 restart
```


### Windows

Just install [Wamp Server](http://www.wampserver.com/) if not already done and launch it.
Our squt installation is located in the cygwin folder, this is why we have to create an alias for Apache, as cygwin is probably not the folder in which you put your PHP sources usually !

So, let's edit httpd.conf (in the system tray, left click on the Wamp icon > Apache > httpd.conf), and add the following at the end of the file :

```
Alias /squt "<path to cygwin>/cygwin/usr/src/squt/" 
<Directory "<path to cygwin>/cygwin/usr/src/squt/">
    Options Indexes FollowSymLinks MultiViews
    AllowOverride all
        Order Allow,Deny
             Allow from all
</Directory>
```

Now restart the Wamp services from the Wamp menu.


## Configuring squt

The only thing to configure inside squt is the way PHP will get the parsing information from the Perl parser. This is in the [front-end/config.php](../blob/master/front-end/config.php) file.



## Running squt


Go to [http://localhost/squt/front-end/squt.html](http://localhost/squt/front-end/squt.html).
For a deeper understanding of squt's features, have a look at the [[User Manual]].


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

Commenting the lines :

```c
ifdef __warn_references
__warn_references(unvis,
    "warning: reference to compatibility unvis(); include <vis.h> for correct reference")
\#endif
```

in /usr/src/mysql-5.0.45/cmd-line-utils/libedit/np/unvis.c (lines 59-62)
seems to fix the issue.