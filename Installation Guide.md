## Ubuntu

First of all, let's install missing dependancies if necessary :

```bash
apt-get install wget make unzip g++ libncurses5-dev
```


Now, let's download squt from GitHub in the folder of your choice, say /usr/src (we'll assume that you use this path in the following steps), then unzip it and remove the original zip :

```bash
cd /usr/src
wget https://github.com/ducksmanager/squt/zipball/master -O squt.zip
unzip squt.zip
mv ducksmanager-squt* squt
rm squt.zip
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


Now, let's buils MySQL from our patched source (now is the time to take a cup of coffee : it can take a while) :

```bash
cd /usr/src/mysql-5.0.45
./configure --with-embedded-server
make
```

All right, now we need to install MyParse, our friend to help us interact with MySQL to parse the queries. Here we go :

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

Done ? Now, if you don't have Apache and PHP, install them (we don't need to install MySQL server since we'll use our own compiled version of it) :

```bash
sudo apt-get install apache2 php5 libapache2-mod-php5
```


## Windows

If not already done, download Cygwin from http://cygwin.com/setup.exe and install it.

In the "Select packages" screen, apart from the default packages, add the following ones :
unzip
gcc-g++
libncurses-devel
wget
cmake
make
libopenssl100



### Known issues

On Windows 8 Developer Preview, bug on make. To prevent it, change the LANG environment variable before :
LANG=fr_FR.UTF-8

```bash
SET LANG=C
```

I get an error on make :
```bash
np/unvis.c:81: error: parse error before "int"
np/unvis.c:86: error: parse error before '{' token
```

Don't really know what is exactly the problem, but commenting the lines
```c
ifdef __warn_references
__warn_references(unvis,
    "warning: reference to compatibility unvis(); include <vis.h> for correct reference")
#endif
```
in path/to/mysql-5.0.45/cmd-line-utils/libedit/np/unvis.c
seems to fix the issue