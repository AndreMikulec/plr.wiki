CHECKLIST
AUG SEP 2026

```
stand-alone _meson.build
-------------------------

- name: Install Windows mingw Software

Garantee needed postgres support is intstalled (this may be TOO much)

pacman -Syu - IN MSYS2
[x] DONE 

----

https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-postgresql

Package	Version	Description


export MINGW_PACKAGE_PREFIX="mingw-w64-ucrt-x86_64"
[x] DONE

pacman -S --needed --noconfirm 

TRY 1 - IN THE MSYS2 SHELL

${MINGW_PACKAGE_PREFIX}-binutils
${MINGW_PACKAGE_PREFIX}-winpty
${MINGW_PACKAGE_PREFIX}-perl
${MINGW_PACKAGE_PREFIX}-curl
${MINGW_PACKAGE_PREFIX}-git
${MINGW_PACKAGE_PREFIX}-meson
${MINGW_PACKAGE_PREFIX}-make
${MINGW_PACKAGE_PREFIX}-make
${MINGW_PACKAGE_PREFIX}-gcc
${MINGW_PACKAGE_PREFIX}-tar
${MINGW_PACKAGE_PREFIX}-gzip
${MINGW_PACKAGE_PREFIX}-readline
${MINGW_PACKAGE_PREFIX}-zlib
${MINGW_PACKAGE_PREFIX}-diffutils
${MINGW_PACKAGE_PREFIX}-git
${MINGW_PACKAGE_PREFIX}-flex
${MINGW_PACKAGE_PREFIX}-bison
${MINGW_PACKAGE_PREFIX}-p7zip
${MINGW_PACKAGE_PREFIX}-tar
${MINGW_PACKAGE_PREFIX}-zstd
${MINGW_PACKAGE_PREFIX}-tools-git
${MINGW_PACKAGE_PREFIX}-libxml2
${MINGW_PACKAGE_PREFIX}-libxslt
${MINGW_PACKAGE_PREFIX}-lz4
${MINGW_PACKAGE_PREFIX}-gcovr
${MINGW_PACKAGE_PREFIX}-lcov

ADD
# mingw-w64-clang-aarch64-gcovr  mingw-w64-ucrt-x86_64-gcovr mingw-w64-clang-x86_64-gcovr NO gcovr
# mingw-w64-clang-aarch64-lcov   mingw-w64-ucrt-x86_64-lcov  mingw-w64-x86_64-lcov           lcov  (PGXS=1 make ... -- binds to the "lcov" library)
# ${MINGW_PACKAGE_PREFIX}-gcovr
# ${MINGW_PACKAGE_PREFIX}-lcov 


IN MSYS2
pacman -S --needed --noconfirm ${MINGW_PACKAGE_PREFIX}-binutils ${MINGW_PACKAGE_PREFIX}-winpty ${MINGW_PACKAGE_PREFIX}-perl ${MINGW_PACKAGE_PREFIX}-curl ${MINGW_PACKAGE_PREFIX}-git ${MINGW_PACKAGE_PREFIX}-meson ${MINGW_PACKAGE_PREFIX}-make ${MINGW_PACKAGE_PREFIX}-make ${MINGW_PACKAGE_PREFIX}-gcc ${MINGW_PACKAGE_PREFIX}-tar ${MINGW_PACKAGE_PREFIX}-gzip ${MINGW_PACKAGE_PREFIX}-readline ${MINGW_PACKAGE_PREFIX}-zlib ${MINGW_PACKAGE_PREFIX}-diffutils ${MINGW_PACKAGE_PREFIX}-git ${MINGW_PACKAGE_PREFIX}-flex ${MINGW_PACKAGE_PREFIX}-bison ${MINGW_PACKAGE_PREFIX}-p7zip ${MINGW_PACKAGE_PREFIX}-tar ${MINGW_PACKAGE_PREFIX}-zstd ${MINGW_PACKAGE_PREFIX}-tools-git ${MINGW_PACKAGE_PREFIX}-libxml2 ${MINGW_PACKAGE_PREFIX}-libxslt ${MINGW_PACKAGE_PREFIX}-lz4 

pacman -S --needed --noconfirm ${MINGW_PACKAGE_PREFIX}-gcovr
pacman -S --needed --noconfirm ${MINGW_PACKAGE_PREFIX}-lcov


[x] DONE

TRY 2 - IN THE MSYS2 SHELL ( Really just for CLANGARM64 )

binutils
winpty
perl
${MINGW_PACKAGE_PREFIX}-curl
git
${MINGW_PACKAGE_PREFIX}-meson
${MINGW_PACKAGE_PREFIX}-make
make
${MINGW_PACKAGE_PREFIX}-gcc
tar
gzip
${MINGW_PACKAGE_PREFIX}-readline
${MINGW_PACKAGE_PREFIX}-zlib
${MINGW_PACKAGE_PREFIX}-diffutils
git
flex
bison
p7zip
tar
zstd
${MINGW_PACKAGE_PREFIX}-tools-git
${MINGW_PACKAGE_PREFIX}-libxml2
${MINGW_PACKAGE_PREFIX}-libxslt
${MINGW_PACKAGE_PREFIX}-lz4
${MINGW_PACKAGE_PREFIX}-gcovr
${MINGW_PACKAGE_PREFIX}-lcov

pacman -S --needed --noconfirm binutils winpty perl ${MINGW_PACKAGE_PREFIX}-curl git ${MINGW_PACKAGE_PREFIX}-meson ${MINGW_PACKAGE_PREFIX}-make make ${MINGW_PACKAGE_PREFIX}-gcc tar gzip ${MINGW_PACKAGE_PREFIX}-readline ${MINGW_PACKAGE_PREFIX}-zlib ${MINGW_PACKAGE_PREFIX}-diffutils git flex bison p7zip tar zstd ${MINGW_PACKAGE_PREFIX}-tools-git ${MINGW_PACKAGE_PREFIX}-libxml2 ${MINGW_PACKAGE_PREFIX}-libxslt ${MINGW_PACKAGE_PREFIX}-lz4 

[x] DONE

pacman -S mingw-w64-ucrt-x86_64-postgresql

[X] DONE

- name: Compile PG using pgSRCversion and PG_SOURCE and Install to here PG_HOME
Skipping - using the PG provided with UCRT64


- name: Windows Meson PG and Meson PL/R Setup Compile and Non-Meson Manual Test
Not this one. I want the OTHER one.

cat _meson_options.txt_postgres_root_additional_plr_option.txt >>         ${PG_SOURCE}/meson_options.txt
echo 'subdir('"'"'plr'"'"')'                                   >> ${PG_SOURCE}/contrib/meson.build


- name: Windows Meson PL/R Setup Compile and Non-Meson Manual Test
THIS ONE

https://cran.r-project.org/bin/windows/base/
R-4.6.1-win.exe
Install R to C:\RINSTALL
[NOTHING TO DO] already there.  Nothing TO DO.

Rgui
shell("start cmd /k", wait =F )
set

R_ARCH=/x64
R_COMPILED_BY=gcc 14.3.0
R_HOME=C:/RINSTALL
R_LIBS_SITE=C:/RINSTALL/site-library
R_LIBS_USER=C:\Users\AnonymousUser\AppData\Local/R/win-library/4.6
R_RTOOLS45_PATH=c:/rtools45/x86_64-w64-mingw32.static.posix/bin;c:/rtools45/usr/bin
R_USER=C:\Users\AnonymousUser\OneDrive\Documents
C:\RINSTALL\bin\x64>Rscript -e "writeLines(R.home())"
AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2
$ pg_config
BINDIR = C:/msys64/ucrt64/bin
PKGLIBDIR = C:/msys64/ucrt64/lib/POSTGR~1
export BINDIR=$(pg_config | grep "^BINDIR" | sed "s/ = /=/" | sed "s/^.*=//")
export BINDIR=$(cygpath $(cygpath -wl "${BINDIR}"))
export PKGLIBDIR=$(pg_config | grep "^PKGLIBDIR" | sed "s/ = /=/" | sed "s/^.*=//")
export PKGLIBDIR=$(cygpath $(cygpath -wl "${PKGLIBDIR}"))

cd /w/APPLICATIONS_DESKTOP/andremikulec_plr_2
[x] DONE

ls -alrt "/c/RINSTALL"
export R_HOME="/c/RINSTALL"
echo "R_HOME: ${R_HOME}"
R_HOME: /c/RINSTALL
[x] DONE

export R_ARCH="/x64"
$ echo "R_ARCH: ${R_ARCH}"
R_ARCH: /x64
[X] DONE


export PATH="${R_HOME}/bin:${PATH}"
echo "PATH: ${PATH}"
PATH: /c/RINSTALL/bin:/w/APPLICATIONS_DESKTOP/gh_windows_amd64/bin:/ucrt64/bin:/ucrt64/bin/site_perl:/ucrt64/bin/vendor_perl:/ucrt64/bin/core_perl:/usr/local/bin:/usr/bin:/bin:/c/Windows/System32:/c/Windows:/c/Windows/System32/Wbem:/c/Windows/System32/WindowsPowerShell/v1.0/
[X] DONE

export R_HOME=$(cygpath $(cygpath -wl "C:\RINSTALL"))
echo "R_HOME: ${R_HOME}"
R_HOME: /c/RINSTALL
[X]
ls -alrt "${R_HOME}"

export PATH="${R_HOME}/bin${R_ARCH}:${PATH}"
echo "PATH: ${PATH}"
$ echo "PATH: ${PATH}"
PATH: /c/RINSTALL/bin/x64:/c/RINSTALL/bin:/
[x]

export rversion=$(Rscript --version | grep -oP "\d+[.]\d+[.]\d+")
echo "rversion: ${rversion}"
rversion: 4.6.1

pg_config

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2
$ pg_config
BINDIR = C:/msys64/ucrt64/bin
INCLUDEDIR = C:/msys64/ucrt64/include
PKGINCLUDEDIR = C:/msys64/ucrt64/include/POSTGR~1
INCLUDEDIR-SERVER = C:/msys64/ucrt64/include/POSTGR~1/server
LIBDIR = C:/msys64/ucrt64/lib
PKGLIBDIR = C:/msys64/ucrt64/lib/POSTGR~1

export BINDIR=$(pg_config | grep "^BINDIR" | sed "s/ = /=/" | sed "s/^.*=//")
export BINDIR=$(cygpath $(cygpath -wl "${BINDIR}"))
echo "BINDIR: ${BINDIR}"
BINDIR: /ucrt64/bin

export PG_HOME=$(dirname "${BINDIR}")
echo "PG_HOME: ${PG_HOME}"
PG_HOME: /ucrt64

ton of stuff there
ls -alrt "${PG_HOME}/lib"

export PATH="${PG_HOME}/lib:${PATH}"
export PATH="${PG_HOME}/bin:${PATH}"
[x] DONE

export pgversion=$(pg_config | grep "^VERSION" | sed "s/ = /=/" | sed "s/^.*=//" | grep -oP '[ ].*$' | grep -oP '\d.*$')
echo "pgversion=${pgversion}" 
pgversion=18.6

export PKGLIBDIR=$(pg_config | grep "^PKGLIBDIR" | sed "s/ = /=/" | sed "s/^.*=//")
export PKGLIBDIR=$(cygpath $(cygpath -wl "${PKGLIBDIR}"))
echo "PKGLIBDIR: ${PKGLIBDIR}"
PKGLIBDIR: /ucrt64/lib/postgresql

$ echo "PKG_CONFIG_PATH: ${PKG_CONFIG_PATH}"
PKG_CONFIG_PATH: /ucrt64/lib/pkgconfig:/ucrt64/share/pkgconfig

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ echo ${PG_HOME}/lib/pkgconfig
/ucrt64/lib/pkgconfig

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ ls -alrt ${PG_HOME}/lib/pkgconfig
total 962
LOTS

cat "${PG_HOME}/lib/pkgconfig/libpq.pc" | sed "s/libpq/libpostgres/g" | sed "s/-lpq/-lpostgres/" > "${PG_HOME}/lib/pkgconfig/libpostgres.pc"
[X] DONE

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ ls -alrt "${PG_HOME}/lib/pkgconfig/libpostgres.pc"
-rw-r--r-- 1 AnonymousUser None 381 Sep  5 20:07 /ucrt64/lib/pkgconfig/libpostgres.pc

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ cat "${PG_HOME}/lib/pkgconfig/libpostgres.pc"
prefix=/ucrt64
includedir=${prefix}/include
libdir=${prefix}/lib

Name: libpostgres
Description: PostgreSQL libpostgres library
URL: https://www.postgresql.org/
Version: 18.6
Requires.private: zlib, libzstd >= 1.4.0, liblz4, openssl
Libs: -L${libdir} -lpostgres
Libs.private: -lsecur32 -pthread -lwldap32 -lintl -lws2_32 -lm -L${libdir} -lpgport -lpgcommon
Cflags: -I${includedir}

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ ls -alrt ${PG_HOME}/lib/libpostgres.a
-rw-r--r-- 1 AnonymousUser None 7428980 Aug 14 12:04 /ucrt64/lib/libpostgres.a

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ ls -alrt ${PG_HOME}/lib/libpostgres.exe.a
ls: cannot access '/ucrt64/lib/libpostgres.exe.a': No such file or directory

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ ls -alrt "${PG_HOME}/lib/libpostgres.dll.a"
ls: cannot access '/ucrt64/lib/libpostgres.dll.a': No such file or directory

NO CHANGE: ${PG_HOME}/lib/libpostgres.a EXISTS
[X] NOTHING TO DO

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ ls -alrt "${PG_HOME}/lib/pkgconfig/libpq.pc"
-rw-r--r-- 1 AnonymousUser None 375 Aug 14 12:04 /ucrt64/lib/pkgconfig/libpq.pc

ls -alrt ${PG_HOME}/lib/pkgconfig

cat libR.pc
YES

cat "libR.pc" | sed "s|R_HOME|${R_HOME}|" | sed "s|R_ARCH|${R_ARCH}|" | sed "s/rversion/${rversion}/"

ADJUSTED TARGET
${PG_HOME}/lib/pkgconfig/libR.pc

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ cat "libR.pc" | sed "s|R_HOME|${R_HOME}|" | sed "s|R_ARCH|${R_ARCH}|" | sed "s/rversion/${rversion}/"
rhome="/c/RINSTALL"
rarch="/x64"
prefix="${rhome}"
exec_prefix="${prefix}"

r_libdir1x="${rhome}/bin${rarch}"
r_libdir2x="${rhome}/lib${rarch}"
rincludedir="${rhome}/include"

Name: libR
Description: R as a library
Version: 4.6.1
Libs: -fopenmp -L${r_libdir1x} -L${r_libdir2x} -lR
Cflags: -I${rincludedir}
Libs.private:

cat "libR.pc" | sed "s|R_HOME|${R_HOME}|" | sed "s|R_ARCH|${R_ARCH}|" | sed "s/rversion/${rversion}/" > ${PG_HOME}/lib/pkgconfig/libR.pc
[X] DONE

cat ${PG_HOME}/lib/pkgconfig/libR.pc

$ cat ${PG_HOME}/lib/pkgconfig/libR.pc
rhome="/c/RINSTALL"
rarch="/x64"
prefix="${rhome}"
exec_prefix="${prefix}"

r_libdir1x="${rhome}/bin${rarch}"
r_libdir2x="${rhome}/lib${rarch}"
rincludedir="${rhome}/include"

Name: libR
Description: R as a library
Version: 4.6.1
Libs: -fopenmp -L${r_libdir1x} -L${r_libdir2x} -lR
Cflags: -I${rincludedir}
Libs.private:

if [ "${PKG_CONFIG_SYSTEM_LIBRARY_PATH}" == "" ]; then export PKG_CONFIG_SYSTEM_LIBRARY_PATH="/usr/lib"; fi
export PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG=$(echo "${PKG_CONFIG_SYSTEM_LIBRARY_PATH}" |  grep -o '^[^:]*')
echo "PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG: ${PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG}"
PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG: /ucrt64/lib

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ echo "${PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG}${R_ARCH}"
/ucrt64/lib/x64

$ ls -arlt "${PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG}${R_ARCH}"
total 1660
-rw-r--r-- 1 AnonymousUser None 1043290 Aug 14 06:20 libR.dll.a
drwxr-xr-x 1 AnonymousUser None       0 Aug 14 06:20 .
drwxr-xr-x 1 AnonymousUser None       0 Sep  4 12:39 ..

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ ls -alrt "${PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG}/R/lib"
ls: cannot access '/ucrt64/lib/R/lib': No such file or directory

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ ls -alrt "${R_HOME}/bin${R_ARCH}/R.dll"
-rwxr-xr-x 1 AnonymousUser None 40513536 Jun 24 10:10 /c/RINSTALL/bin/x64/R.dll

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ export GITHUB_WORKSPACE=$(pwd)

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ echo "GITHUB_WORKSPACE: ${GITHUB_WORKSPACE}"
GITHUB_WORKSPACE: /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY

pushd "${R_HOME}/bin${R_ARCH}"

/c/RINSTALL/bin/x64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
AnonymousUser@ANONYMOUSU UCRT64 /c/RINSTALL/bin/x64
$
/c/RINSTALL/bin/x64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY

AnonymousUser@ANONYMOUSU UCRT64 /c/RINSTALL/bin/x64
$

cat ${GITHUB_WORKSPACE}/create_an_R_import_library_if_needed.sh

AnonymousUser@ANONYMOUSU UCRT64 /c/RINSTALL/bin/x64
$  gendef  -         R.dll >     R.def
 * [R.dll] Found PE+ image
[x] DONE

AnonymousUser@ANONYMOUSU UCRT64 /c/RINSTALL/bin/x64
$ dlltool --dllname R.dll --def R.def --output-lib libR.dll.a
[X] DONE

# Put libR.dll.a into the general library location {...ORIG}${R_ARCH}/libR.dll.a

ls -alrt "${PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG}${R_ARCH}

AnonymousUser@ANONYMOUSU UCRT64 /c/RINSTALL/bin/x64
$ rm "${PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG}${R_ARCH}"/libR.dll.a

echo "${PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG}${R_ARCH}"
AnonymousUser@ANONYMOUSU UCRT64 /c/RINSTALL/bin/x64
$ echo "${PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG}${R_ARCH}"
/ucrt64/lib/x64

AnonymousUser@ANONYMOUSU UCRT64 /c/RINSTALL/bin/x64
$ mv libR.dll.a "${PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG}${R_ARCH}/libR.dll.a"

AnonymousUser@ANONYMOUSU UCRT64 /c/RINSTALL/bin/x64
$ ls -alrt "${PKG_CONFIG_SYSTEM_LIBRARY_PATH_ORIG}${R_ARCH}/libR.dll.a"
-rw-r--r-- 1 AnonymousUser None 1043290 Sep  5 20:32 /ucrt64/lib/x64/libR.dll.a

AnonymousUser@ANONYMOUSU UCRT64 /c/RINSTALL/bin/x64
$ popd # from "${R_HOME}/bin${R_ARCH}"
/w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ ls -arlt  "${PG_HOME}"
total 1684
drwxr-xr-x 1 AnonymousUser None 0 May 16 13:09 x86_64-w64-mingw32
drwxr-xr-x 1 AnonymousUser None 0 Jun 24 07:45 ..
drwxr-xr-x 1 AnonymousUser None 0 Aug 13 22:15 .
drwxr-xr-x 1 AnonymousUser None 0 Aug 14 02:58 etc
drwxr-xr-x 1 AnonymousUser None 0 Aug 25 22:53 share
drwxr-xr-x 1 AnonymousUser None 0 Sep  4 12:39 bin
drwxr-xr-x 1 AnonymousUser None 0 Sep  4 12:39 include
drwxr-xr-x 1 AnonymousUser None 0 Sep  4 12:39 lib

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ ls -arlt  "${PG_HOME}/contrib"
ls: cannot access '/ucrt64/contrib': No such file or directory

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ mkdir     "${PG_HOME}/contrib"

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ mkdir     "${PG_HOME}/contribplr"

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ cp -R   * "${PG_HOME}/contribplr"

----

AnonymousUser@ANONYMOUSU UCRT64 /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY
$ pushd     "${PG_HOME}/contribplr"
/ucrt64/contribplr /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr

mv  meson.build __meson.build.ROOT_CONTRIB_METHOD.HIDDEN
mv _meson.build   meson.build
mv _meson_options.txt meson_options.txt

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ cat meson.build

----

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ cat meson_options.txt

option('R_HOME',  type : 'string', value : '', description : 'Path before the R "include" directory')
option('PG_HOME', type : 'string', value : '', description : 'Path before the PostgreSQL "include" directory')

----

meson setup --prefix="${PG_HOME}/contrib/plr" -Dbuildtype=release -Ddebug=false -Db_pie=true -DR_HOME="${R_HOME}" -DPG_HOME="${PG_HOME}" ../contrib/plr
AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ meson setup --prefix="${PG_HOME}/contrib/plr" -Dbuildtype=release -Ddebug=false -Db_pie=true -DR_HOME="${R_HOME}" -DPG_HOME="${PG_HOME}" ../contrib/plr

The Meson build system
Version: 1.12.0
Source dir: C:/msys64/ucrt64/contribplr
Build dir: C:/msys64/ucrt64/contrib/plr
Build type: native build
Project name: plr
Project version: 8_4_8_7
C compiler for the host machine: cc (gcc 16.2.0 "cc (Rev3, Built by MSYS2 project) 16.2.0")
C linker for the host machine: cc ld.bfd 2.47.20260726
Host machine cpu family: x86_64
Host machine cpu: x86_64
Found pkg-config: YES (C:\msys64\ucrt64\bin/pkg-config.exe) 3.0.5
Run-time dependency libr found: YES 4.6.1
Run-time dependency libpostgres found: YES 18.6
Message: begin -DDLSUFFIX=".dll"
Message: end   -DDLSUFFIX=".dll"
Build targets in project: 1

plr 8_4_8_7

  Required Dependencies
    libR              : YES 4.6.1
    libpostgres (fake): YES 18.6

  User defined options
    PG_HOME           : C:/msys64/ucrt64
    R_HOME            : C:/RINSTALL
    b_pie             : true
    buildtype         : release
    debug             : false
    prefix            : C:/msys64/ucrt64/contrib/plr

Found ninja-1.13.2 at C:\msys64\ucrt64\bin/ninja.exe

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
meson compile -C ../contrib/plr  -v

[6/6] "cc"  -o plr.dll plr.dll.p/plr.c.obj plr.dll.p/pg_conversion.c.obj plr.dll.p/pg_backend_support.c.obj plr.dll.p/pg_userfuncs.c.obj plr.dll.p/pg_rsupport.c.obj "-Wl,--allow-shlib-undefined" "-Wl,-O1" "-shared" "-Wl,--start-group" "-Wl,--out-implib=plr.dll.a" "-fopenmp" "c:/RINSTALL/bin/x64/R.dll" "C:/msys64/ucrt64/lib/libpostgres.a" "-Wl,--subsystem,console" "-lkernel32" "-luser32" "-lgdi32" "-lwinspool" "-lshell32" "-lole32" "-loleaut32" "-luuid" "-lcomdlg32" "-ladvapi32" "-Wl,--end-group"


AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ ls -alrt ../contrib/plr
total 240
drwxr-xr-x 1 AnonymousUser None      0 Sep  5 20:49 ..
-rw-r--r-- 1 AnonymousUser None    180 Sep  5 20:49 CACHEDIR.TAG
-rw-r--r-- 1 AnonymousUser None    111 Sep  5 20:49 .hgignore
-rw-r--r-- 1 AnonymousUser None     94 Sep  5 20:49 .gitignore
drwxr-xr-x 1 AnonymousUser None      0 Sep  5 20:49 meson-logs
-rw-r--r-- 1 AnonymousUser None   6671 Sep  5 20:49 build.ninja
-rw-r--r-- 1 AnonymousUser None   3297 Sep  5 20:49 compile_commands.json
drwxr-xr-x 1 AnonymousUser None      0 Sep  5 20:49 meson-private
drwxr-xr-x 1 AnonymousUser None      0 Sep  5 20:49 meson-info
drwxr-xr-x 1 AnonymousUser None      0 Sep  5 20:51 plr.dll.p  (DIRECTORY)
-rw-r--r-- 1 AnonymousUser None  39844 Sep  5 20:51 .ninja_deps
-rw-r--r-- 1 AnonymousUser None  27934 Sep  5 20:51 plr.dll.a
-rwxr-xr-x 1 AnonymousUser None 140284 Sep  5 20:51 plr.dll
-rw-r--r-- 1 AnonymousUser None    417 Sep  5 20:51 .ninja_log
drwxr-xr-x 1 AnonymousUser None      0 Sep  5 20:51 .

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ echo $(cygpath -w "../contrib/plr")
C:\msys64\ucrt64\contrib\plr

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ echo $PKGLIBDIR
/ucrt64/lib/postgresql

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$  cp ../contrib/plr/plr.dll   "${PKGLIBDIR}"

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$  ls -alrt                    "${PKGLIBDIR}/plr.dll"
-rwxr-xr-x 1 AnonymousUser None 140284 Sep  5 21:15 /ucrt64/lib/postgresql/plr.dll

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ cp ../contrib/plr/plr.dll.a "${PKGLIBDIR}"

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ ls -alrt                         "${PKGLIBDIR}/plr.dll.a"
-rw-r--r-- 1 AnonymousUser None 27934 Sep  5 21:16 /ucrt64/lib/postgresql/plr.dll.a

export SHAREDIR=$(pg_config | grep "^SHAREDIR" | sed "s/ = /=/" | sed "s/^.*=//")
export SHAREDIR=$(cygpath $(cygpath -wl "${SHAREDIR}"))
echo "pg_config SHAREDIR: ${SHAREDIR}"

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ echo "pg_config SHAREDIR: ${SHAREDIR}"
pg_config SHAREDIR: /ucrt64/share/postgresql

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ cp plr.control "${SHAREDIR}/extension"

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ ls -alrt       "${SHAREDIR}/extension/plr.control"
-rw-r--r-- 1 AnonymousUser None 175 Sep  5 21:23 /ucrt64/share/postgresql/extension/plr.control

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ ls -alrt ${SHAREDIR}/extension
MUCH

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ cp plr--*.sql  "${SHAREDIR}/extension"

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ ls -alrt        ${SHAREDIR}/extension/plr--*.sql
MUCH

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ echo "whoami: $(whoami)"
whoami: AnonymousUser

export WORKSPACE="${GITHUB_WORKSPACE}"

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ export WORKSPACE="${GITHUB_WORKSPACE}"

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ echo "WORKSPACE: ${WORKSPACE}"
WORKSPACE: /w/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ initdb -D ${WORKSPACE}/PGDATA

initdb: warning: enabling "trust" authentication for local connections
initdb: hint: You can change this by editing pg_hba.conf or using the option -A, or --auth-local and --auth-host, the next
 time you run initdb.

Success. You can now start the database server using:

    ^"C^:^\msys64^\ucrt64^\bin^\pg^_ctl^" -D W:/APPLICATIONS_DESKTOP/andremikulec_plr_2_meson_test_coverage_PLAY/PGDATA -l
 logfile start


AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ pg_ctl -D ${WORKSPACE}/PGDATA -l logfile start
waiting for server to start.... done
server started

export PGUSER=$(whoami)

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ export PGUSER=$(whoami)

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ echo "PGUSER: ${PGUSER}"
PGUSER: AnonymousUser

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ psql -d postgres                 -c "SELECT version();"
                              version
-------------------------------------------------------------------
 PostgreSQL 18.6 on x86_64-windows, compiled by gcc-16.2.0, 64-bit
(1 row)


AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ psql -d postgres                 -c "SELECT current_setting('server_version_num') "server_version_num";"
 server_version_num
--------------------
 180006
(1 row)

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr
$ "${PKGLIBDIR}/pgxs/src/test/regress/pg_regress" --bindir="${BINDIR}" --dbname=pl_regression plr bad_fun opt_window do out_args plr_transaction opt_window_frame parallel || (cat regression.diffs && false)
# using postmaster on localhost, default port
ok 1         - plr                                       340 ms
ok 2         - bad_fun                                   131 ms
ok 3         - opt_window                                131 ms
ok 4         - do                                        136 ms
ok 5         - out_args                                  165 ms
ok 6         - plr_transaction                           177 ms
ok 7         - opt_window_frame                          167 ms
ok 8         - parallel                                 1974 ms
1..8
# All 8 tests passed.

AnonymousUser@ANONYMOUSU UCRT64 /ucrt64/contribplr


CORRECT ANSWER
meson test -C ../contrib/plr --list
meson test -C ../contrib/plr "plr:regress" -v || (cat regression.diffs && false)
THIS IS CORRECT
meson test -C ../contrib/plr "plr:regress" -v || (cat ../contrib/plr/regression.diffs && false)

```
