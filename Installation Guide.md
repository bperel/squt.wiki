## Installing dependencies

### Debian/Ubuntu


First of all, let's install missing dependencies if necessary :

```bash
apt-get install git unzip zlib1g zlib1g-dev g++ perl libncurses5-dev wget cmake make openssl patch autoconf npm
```

If you don't have Apache or PHP, install the following packages too :

```bash
apt-get install apache2 php5 libapache2-mod-php5
```

Then, go to the "The main thing" part, hereunder on this page, for the rest of the installation.

### Windows


If not already done, download Cygwin from http://cygwin.com/setup-x86.exe (32-bit machine) or http://cygwin.com/setup-x86_64.exe (64-bit machine). I recommand to put in on a drive root, for instance C:\cygwin : Cygwin doesn't like spaces in paths. Now run it.

Check "Install from Internet".
On the Choose Download Site(s) screen, select a distro mirror.
Click "Next" until the end of the process, without adding any additional package for the moment.

Now we're going to relaunch Cygwin, but this time we will specify an extra mirror address, in order to get packages that default mirrors don't have. To do so, launch Cygwin the following way from your cmd.exe shell :

```bash
<path to cygwin>/bin/cygstart -- <path to cygwin>/setup.exe -K http://cygwinports.org/ports.gpg
```

On the "Choose Download Site(s)" screen, choose some server in the list (for instance ftp://cygwin.mirrors.pair.com), then enter ftp://ftp.cygwinports.org/pub/cygwinports in the "User URL" field and press Add. Make sure that the two server names are highlighted, then click on "Next".

On the "Select packages" screen, add the following ones using the "Search" input field (leave the default ones checked ; if several versions of the packages are proposed, check the most recent one) :
```
git
unzip
zlib
mingw-zlib1
gcc-g++
perl
readline
libncurses-devel
wget
cmake
make
libopenssl100
patch
```

Click "Next" and wait until the end of the packages download and installation.

Then, launch cygwin.bat from the Cygwin installation path and go to the next section.

## The main thing

### Fetching the sources

Now, let's clone squt and its submodules from GitHub in a directory, say /usr/src (we'll assume that you use this path in the following steps) :

```bash
cd /usr/src
git config --system http.sslverify false
git clone --recursive --progress -v  "git://github.com/bperel/squt.git"
git config --system http.sslverify true
cd squt
```

There are 2 ways to install squt : running a script that will do all the job ; or launching the commands one by one if you prefer to understand what you are doing.

### Installing the quick way

squt has a Bash script allowing you to install it easily. 
If you prefer to understand exactly what you are doing, follow the next section. You will run the same commands as those of the Bash script named install_squt.sh.

To install squt the quick way, just run this command :

```bash
sh install_squt.sh
```

And let it run.

Note that arguments can be specified to this bash script in order, for instance, to indicate a specific MySQL version to download and/or use. Type

```bash
sh install_squt.sh --help
```

for usage information (end of note).

Once you have run the script, skip to "Configuring Apache".

### Installing the verbose way

squt uses the MySQL source code to parse queries. That's why we now need to download MySQL 5.0.96's tgz (once again, I personally use /usr/src ; 5.0.45 to 5.0.96 are the only MySQL versions officially supported by the parser for now), then let's extract it and remove the original tgz:

```bash
cd /usr/src
wget https://dev.mysql.com/get/Downloads/MySQL-5.0/mysql-5.0.96.tar.gz
tar xvzf mysql-5.0.96.tar.gz
rm mysql-5.0.96.tar.gz
```

In order to make MyParse (the Perl module that will parse your MySQL queries) work, we need to patch the MySQL source :

```bash
cd /usr/src/mysql-5.0.96
cat /usr/src/squt/parser/DBIx-MyParse-0.88/patches/mysql-5.0.96.patch | patch -p1
```


Now, let's build MySQL from our patched source (now is the time to take a cup of coffee : it can take a while) :

```bash
export CC="gcc -fPIC"
export CXX="g++ -fPIC"
cd /usr/src/mysql-5.0.96
./configure --with-embedded-server --enable-shared
make
```

Note that adding the fPIC option to gcc and g++ allows to prevent having a bug related to MySQL's MakeFile. We will set the modified variables to their original values again at the end of the installation process.

To complete our work with the compilation of MySQL we need to share the MySQL library :
```bash
cd /usr/src/mysql-5.0.96
cd sql/share
make install
```

All right, now we need to install our parser friend MyParse, and the JSON module that it needs. Here we go :

```bash
cd /usr/src/squt/parser/DBIx-MyParse-0.88/
PERL_MM_USE_DEFAULT=1 perl -MCPAN -e 'install JSON::PP'
perl Makefile.PL /usr/src/mysql-5.0.96
```

We're nearly there ! Let's install MyParse :

```bash
make install
mkdir /tmp/myparse
mkdir /tmp/myparse/test
make test
export CC="gcc"
export CXX="g++"
```

Done ? No error ? All is left to do is configuring Apache a bit, then squt ! It will be quick.


## Configuring Apache and setting permissions

### Debian/Ubuntu

Edit httpd.conf or apache.conf (located in /etc/apache2), and add the following at the end of the file :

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

Note : if Apache complains with a message like this : 

> Restarting web server: apache2apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1 for ServerName


Add the following line to the configuration file you just edited :
```
ServerName localhost
```
and restart Apache again.
(end of note)

We also need to make sure the log file is accessible from PHP :
```
chmod 666 /usr/src/squt/front-end/error_output.log
```

Finally, a Grunt task allows to include squt's JavaScript source files into squt.html, our front-end page. A concatenated squt.js file is also generated : 
```
npm install
npm install grunt-cli
grunt
```

### Windows

Install [Wamp Server](http://www.wampserver.com/) if you haven't already, then launch it.
Our squt installation is located in the cygwin folder, this is why we have to create an alias for Apache, as cygwin is probably not the folder in which you put your PHP sources usually.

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

Note : if you see in the Apache logs that it complains with a message like this : 

> Restarting web server: apache2apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1 for ServerName

Add the following line to the configuration file you just edited :
```
ServerName localhost
```
and restart Wamp again.
(end of note)

## Configuring squt

The only thing to configure in squt is the path where squt is installed (if you chose the same paths as me, it's /usr/src) and, if using Cygwin on Windows, where Cygwin is installed. This configuration is located in the [front-end/conf.ini](../blob/master/front-end/conf.ini) file.



## Running squt


Go to [http://localhost/squt/front-end/squt.html](http://localhost/squt/front-end/squt.html).
For a deeper understanding of squt's features, have a look at the [[Features]] page.


## Known issues

### Bug with Cygwin, Windows 8 and the LANG environment variable

On Windows 8, an issue on make can occur. If you see this error; change the LANG environment variable before running make again :

```bash
SET LANG=fr_FR.UTF-8
```