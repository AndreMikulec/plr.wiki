AUG/SEP 2026
```
rem Cygwin 64 bit on Github Actions (ADJUSTED FOR ANDRE)


rem Github Actions x64 pacakges

OVERVIEW
cygrunsrv pkg-config meson gendef gcc-core make tar gzip libreadline7 zlib icu-devel bison perl flex libreadline-devel libssl-devel libxml2-devel libxslt-devel openldap-devel zlib-devel libintl-devel libcrypt-devel p7zip postgresql-client postgresql postgresql-devel libpq-devel R R-debuginfo

rem RUN AS ADMINISTRATOR TO AVOID ...
rem User has NO symlink creation right
rem note: Hand installation over to elevated child process.


rem In the Cygwin Setup command-line interface (setup-x86_64.exe or setup-x86.exe), 
rem the flag -l (or --local-package-dir) specifies the local package directory. 
rem This is the local folder where the setup program stores or looks 
rem for downloaded package files (the package cache)

rem https://cygwin.com/setup-x86_64.exe

set CYG_ARCH=x86_64
set CYG_ROOT=C:\cygwin64
mkdir %CYG_ROOT%

set CYG_CACHE=C:\cygwin64.Downloads
mkdir %CYG_CACHE%

set CYG_MIRROR="https://mirrors.kernel.org/sourceware/cygwin/"
set CYG_SETUP_DOWNLOAD_URL="http://cygwin.com/setup-%CYG_ARCH%.exe"
set unsupported_flag="  "

cd /d "%CYG_CACHE%"

notepad ALWAYS_AND_ONLY_INSTALL_AS_ADMINISTRATOR_SO_SYMLINKS_WORK.txt

rem appveyor DownloadFile %CYG_SETUP_DOWNLOAD_URL% -FileName setup.exe

curl %CYG_SETUP_DOWNLOAD_URL% -o %CYG_CACHE%\setup.exe

setup.exe %unsupported_flag% -qnNdO -v -R "%CYG_ROOT%" -s "%CYG_MIRROR%" -l "%CYG_CACHE%" || type "%CYG_ROOT%\var\log\setup.log.full" || type "%CYG_ROOT%\var\log\setup.log"

setup.exe %unsupported_flag% -qnNdO -R "%CYG_ROOT%" -s "%CYG_MIRROR%" -l "%CYG_CACHE%" -P cygrunsrv -P pkg-config -P meson -P gendef -P gcc-core -P make -P tar -P gzip -P libreadline7 -P zlib -P icu-devel -P bison -P perl -P flex -P libreadline-devel -P libssl-devel -P libxml2-devel -P libxslt-devel -P openldap-devel -P zlib-devel -P libintl-devel -P libcrypt-devel -P p7zip -P postgresql-client -P postgresql -P postgresql-devel -P libpq-devel -P R -P R-debuginfo

-----

rem Cygwin 32 bit on Appveyor (ADJUSTED FOR ANDRE)

set CYG_ARCH=x86
set CYG_ROOT=C:\cygwin
set CYG_CACHE=C:\cygwin.Downloads

set CYG_MIRROR="http://ctm.crouchingtigerhiddenfruitbat.org/pub/cygwin/circa/2022/06/12/123302/"
set CYG_SETUP_DOWNLOAD_URL="http://ctm.crouchingtigerhiddenfruitbat.org/pub/cygwin/setup/snapshots/setup-x86-2.919.exe"
set unsupported_flag="  "

appveyor DownloadFile %CYG_SETUP_DOWNLOAD_URL% -FileName setup.exe

rem cygwin install (verbose to help see HTTP 404 errors)
setup.exe %unsupported_flag% -qnNdO -v -R "%CYG_ROOT%" -s "%CYG_MIRROR%" -l "%CYG_CACHE%" || type "%CYG_ROOT%\var\log\setup.log.full" || type "%CYG_ROOT%\var\log\setup.log"

(rest same as 64bit)

---

Double Click "Cygwin64 Terminal" (DO NOT RUN AS ADMINISTRATOR)


rem Copying skeleton files.
rem These files are for the users to personalise their cygwin experience.
rem 
rem They will never be overwritten nor automatically updated.
rem 
rem './.bashrc' -> '/home/AnonymousUser//.bashrc'
rem './.bash_profile' -> '/home/AnonymousUser//.bash_profile'
rem './.inputrc' -> '/home/AnonymousUser//.inputrc'
rem './.profile' -> '/home/AnonymousUser//.profile'
rem 
rem AnonymousUser@ANONYMOUSU ~
rem $


Replace out this C:\cygwin64\home\AnonymousUser\.bash_profile
with this        W:\git_SOME_REPOSITORIES\expressions\msi_amd_1_C_cygwin64_home_AnonymousUser_.bash_profile
type             C:\cygwin64\home\AnonymousUser\.bash_profile

rem - ACTUALLY DOES
rem export SHELLOPTS=igncr
rem export CHERE_INVOKING=1
rem export CYGWIN="winsymlinks:native"
rem export PATH=/usr/local/bin:/usr/bin:/usr/lib/lapack:/bin:/usr/sbin:/sbin:$(cygpath ${SYSTEMROOT})/system32:$(cygpath ${SYSTEMROOT}):$(cygpath ${SYSTEMROOT})/System32/Wbem


Shut down "Cygwin64 Terminal" (DO NOT RUN AS ADMINISTRATOR)

"Cygwin64 Terminal" Right Click -> Run as Administrator

rem Windows Service manager "CYGWIN cygserver" (Note that starts "Automatic")
CYGWIN RUN AS ADMINISTRATOR

cygserver-config --yes

rem Generating /etc/cygserver.conf file

rem The service has been installed under LocalSystem account.
rem To start it, call `net start cygserver' or `cygrunsrv -S cygserver'. 

rem Further configuration options are available by editing the configuration
rem file /etc/cygserver.conf.  Please read the inline information in that
rem file carefully. The best option for the start is to just leave it alone.
rem 
rem Basic Cygserver configuration finished. Have fun!

rem ROUND 2

rem Overwrite existing /etc/cygserver.conf file? (yes/no) yes

rem The service has been installed under LocalSystem account.
rem To start it, call `net start cygserver' or `cygrunsrv -S cygserver'. 
rem
rem Further configuration options are available by editing the configuration
rem file /etc/cygserver.conf.  Please read the inline information in that
rem file carefully. The best option for the start is to just leave it alone.
rem
rem Basic Cygserver configuration finished. Have fun!

rem ROUND 2
rem Overwrite existing /etc/cygserver.conf file? (yes/no) yes

rem PLEASE set "CYGWIN cygserver" to MANUAL START


RUN 

type %CYG_ROOT%\etc\defaults\etc\cygserver.conf
copy %CYG_ROOT%\etc\defaults\etc\cygserver.conf %CYG_ROOT%\etc\defaults\etc\cygserver.conf.original
echo kern.ipc.shmmni 32767 >> %CYG_ROOT%\etc\defaults\etc\cygserver.conf
echo kern.ipc.shmseg 32767 >> %CYG_ROOT%\etc\defaults\etc\cygserver.conf

CYGWIN RUN AS ADMINISTRATOR (START IT)
cygrunsrv -S cygserver
rem STOP IT
rem cygrunsrv -E cygserver

initdb --pgdata=data --auth=trust --encoding=utf8 --locale=C
pg_ctl -D data -l logfile start
REM pg_ctl -D data -l logfile stop

rem FATAL: could not create any TCP/IP sockets means the database server cannot bind 
rem to its assigned network address and port. 
rem This is almost always caused by another process already using port 5432 

Shut down "Cygwin64 Terminal" ADMINISTRATOR


"Cygwin64 Terminal" 


-----------
-- BEGIN --

AnonymousUser@ANONYMOUSU ~
$ whoami
AnonymousUser

unset PGUSER
unset PGDATABASE
export | grep PG

psql -d postgres                  -c "\l"

psql -d postgres                  -c "CREATE ROLE anonymoususer WITH LOGIN SUPERUSER;"
psql -d postgres                  -c "CREATE DATABASE anonymoususer OWNER anonymoususer;"

# because not all lowercase
# AnonymousUser
export PGUSER=anonymoususer
export PGDATABASE=anonymoususer

psql                              -c "CREATE ROLE postgres WITH LOGIN SUPERUSER;"
psql                  -d postgres -c "ALTER DATABASE postgres OWNER TO postgres;"
psql                  -d postgres -c "REASSIGN OWNED BY AnonymousUser TO postgres;"

# (Just ONLY the USER-DATABASE pair mappings must exist for automatic unconstrained logging-in.)

psql -c "SELECT version();"
psql -c "SELECT current_setting('server_version_num') "server_version_num";"

-- END --
---------

GOOD
Rscript --version
Rscript --vanilla -e "writeLines(paste0('R_HOME: ', R.home()))"
Rscript --vanilla -e "print(R.version)"

set R_HOME=%CYG_ROOT%\lib\R

----

if exists Rscript then Rscript else Rterm

rw2000 - R-2.0.0 for Windows
bin
  R
  Rcmd
  Rterm

R-2.11.0 for Windows
Download R 2.11.0 for Windows (33 megabytes, 32 bits)
Download R 2.11.0 for Windows (34 megabytes, 64 bits)
R-2.11.0-win64.exe
C:\Program Files\R\R-2.11.0-x64 jrsoft
bin
  R
  Rcmd
  Rscript
  Rterm

R-2.12.0 for Windows (32/64 bit) (October, 2010)
R 2.12.0 (October, 2010)
C:\Program Files\R\R-2.12.0
C:\Program Files\R\R-2.12.0\bin
bin
  R
  Rscript
bin\i386
bin\x64
  R
  Rcmd
  Rscript
  Rterm

W:\APPLICATIONS_DESKTOP\R-x.y._>"%R_HOME%\bin\Rscript" --vanilla -e "stopifnot(sum(c(2, 4, 6)) == 12); cat(\"R runtime works\n\")"
R runtime works

Rscript --version
Rscript --vanilla -e "writeLines(paste0('R_HOME: ', R.home()))"
Rscript --vanilla -e "print(R.version)"

CYGWIN, R, and POSTGRES

AnonymousUser@ANONYMOUSU ~
$ Rscript --version
Rscript (R) version 4.4.2 (2024-10-31)

AnonymousUser@ANONYMOUSU ~
$ Rscript --vanilla -e "writeLines(paste0('R_HOME: ', R.home()))"

AnonymousUser@ANONYMOUSU ~
$ Rscript --vanilla -e "print(R.version)"
               _
platform       x86_64-pc-cygwin
arch           x86_64
os             cygwin
system         x86_64, cygwin
status
major          4
minor          4.2
year           2024
month          10
day            31
svn rev        87279
language       R
version.string R version 4.4.2 (2024-10-31)
nickname       Pile of Leaves

AnonymousUser@ANONYMOUSU ~
$ pg_config
BINDIR = /usr/bin

----

TROUBLESHOOT R
Regular Command Prompt Quick Install R
--------------------------------------

set CYG_ARCH=x86_64
set CYG_ROOT=C:\cygwin64_2
mkdir %CYG_ROOT%

set CYG_CACHE=C:\cygwin64.Downloads_2
mkdir %CYG_CACHE%

set CYG_MIRROR="https://mirrors.kernel.org/sourceware/cygwin/"
set CYG_SETUP_DOWNLOAD_URL="http://cygwin.com/setup-%CYG_ARCH%.exe"
set unsupported_flag="  "

cd /d "%CYG_CACHE%"

curl %CYG_SETUP_DOWNLOAD_URL% -o %CYG_CACHE%\setup.exe

setup.exe %unsupported_flag% -qnNdO -R "%CYG_ROOT%" -s "%CYG_MIRROR%" -l "%CYG_CACHE%" -P R

C:\cygwin64_2\Cygwin.bat
rem R
rem str(0)

```


