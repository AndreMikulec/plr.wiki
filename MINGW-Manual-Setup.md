AUG/SEP 2026
```
export ORIGINAL_PATH=${PATH}
echo  "ORIGINAL_PATH: ${ORIGINAL_PATH}"
export OLD_PATH=${PATH}
echo  "OLD_PATH: ${OLD_PATH}"
#
echo  "PATH: ${PATH}"

export PKGLIBDIR=$(cygpath $(cygpath -wl $(pg_config --pkglibdir)))
echo  "PKGLIBDIR: ${PKGLIBDIR}"
export PKGINCLUDEDIR=$(cygpath $(cygpath -wl $(pg_config --pkgincludedir)))
echo  "PKGINCLUDEDIR: ${PKGINCLUDEDIR}"
export BINDIR=$(cygpath $(cygpath -wl $(pg_config --bindir)))
echo  "BINDIR: ${BINDIR}"
export INCLUDEDIR=$(cygpath $(cygpath -wl $(pg_config --includedir)))
echo  "INCLUDEDIR: ${INCLUDEDIR}"
export SHAREDIR=$(cygpath $(cygpath -wl $(pg_config --sharedir)))
echo  "SHAREDIR: ${SHAREDIR}"
export LIBDIR=$(cygpath $(cygpath -wl $(pg_config --libdir)))
echo  "LIBDIR: ${LIBDIR}"
export INCLUDEDIR_SERVER=$(cygpath $(cygpath -wl $(pg_config --includedir-server)))
echo  "INCLUDEDIR_SERVER: ${INCLUDEDIR_SERVER}"
export SYSCONFDIR=$(cygpath $(cygpath -wl $(pg_config --sysconfdir)))
echo  "SYSCONFDIR: ${SYSCONFDIR}"
export PG_HOME=$(dirname "${BINDIR}")
echo  "PG_HOME: ${PG_HOME}"
export PG_PATHS="${BINDIR}:${LIBDIR}" # pg_config.exe postgres.exe # postgres.a
echo  "PG_PATHS: ${PG_PATHS}"

echo  "ORIGINAL_PATH: ${ORIGINAL_PATH}"
#
export OLD_PATH=${PATH}
echo  "OLD_PATH: ${OLD_PATH}"
#
export PATH="${PG_PATHS}:${PATH}"
#
echo  "PATH: ${PATH}"
#
export OLD_PATH=${PATH}

# WIN32 postgres as a library libpostgres
echo "WIN32 Msys postgres provided LIBDIR postgres.a"
ls -alrt  ${LIBDIR}/libpostgres.a                    

echo "libpostgres.pc" # I created from libpq.pc (from the "WIN32 Msys postgres provided")
cat                  ${LIBDIR}/pkgconfig/libpq.pc |                                          sed "s/libpq/libpostgres/g" | sed "s/-lpq/-lpostgres/" 
cat                  ${LIBDIR}/pkgconfig/libpq.pc | sed "s|${MSYSTEM_PREFIX}|${PG_HOME}|g" | sed "s/libpq/libpostgres/g" | sed "s/-lpq/-lpostgres/" 
ls -alrt ${MSYSTEM_PREFIX}/lib/pkgconfig/libpostgres.pc
ls -alrt             ${LIBDIR}/pkgconfig/libpostgres.pc
ls -alrt        ${PG_HOME}/lib/pkgconfig/libpostgres.pc
ls -alrt             ${PKG_CONFIG_PATH}/libpostgres.pc
echo "Contents of libpostgres.pc"
cat                  ${PKG_CONFIG_PATH}/libpostgres.pc


echo "User supplied R_HOME"
export R_HOME=$(cygpath $(cygpath -wl "C:\RINSTALL"))
echo  "R_HOME: ${R_HOME}"
echo "User supplied R_ARCH"
export R_ARCH="/x64"
echo  "R_ARCH: ${R_ARCH}"
# IMPORTANT for Msys interactive R or Rscript, 
#   the ${R_HOME}/bin${R_ARCH} must be in front or ONLY in the PATH
export R_PATHS=${R_HOME}/bin${R_ARCH}
echo  "R_PATHS: ${R_PATHS}"

echo  "ORIGINAL_PATH: ${ORIGINAL_PATH}"
#
export OLD_PATH=${PATH}
echo  "OLD_PATH: ${OLD_PATH}"
#
export PATH="${R_PATHS}:${PATH}"
#
echo  "PATH: ${PATH}"
#
export OLD_PATH=${PATH}


echo "Verify running R_HOME"
# "l" long path protection
export R_HOME=$(cygpath $(cygpath -wl $(Rscript --vanilla -e "writeLines(R.home())")))
echo  "R_HOME: ${R_HOME}"
export rversion=$(Rscript --version | grep -oP "\d+[.]\d+[.]\d+")
echo  "rversion: ${rversion}"

echo "R library"
ls -alrt ${R_HOME}/bin${R_ARCH}/R.dll

echo "WIN32 R module definition file (.def) and R import library (.dll.a) created here in ${R_HOME}/bin${R_ARCH}"
# gendef  -         R.dll >     R.def
# dlltool --dllname R.dll --def R.def --output-lib libR.dll.a
ls -alrt ${R_HOME}/bin${R_ARCH}/R.def

# Environment variable PKG_CONFIG_SYSTEM_LIBRARY_PATH only Provided ONLY BY MSys
# Operating System specific
# Better solution to find -- pkg-config --debug --cflags --libs libXYZ 2>&1 | grep "pkgconf_pkg_scan_dir" | grep "scanning dir"
if [ "${PKG_CONFIG_SYSTEM_LIBRARY_PATH}" == "" ]; then export PKG_CONFIG_SYSTEM_LIBRARY_PATH="/usr/lib"; fi
# 
# mkdir            ${PKG_CONFIG_SYSTEM_LIBRARY_PATH}${R_ARCH}
echo "WIN32 R import library moved to here ${PKG_CONFIG_SYSTEM_LIBRARY_PATH}${R_ARCH}/libR.dll.a"
# mv    libR.dll.a ${PKG_CONFIG_SYSTEM_LIBRARY_PATH}${R_ARCH}/libR.dll.a
ls -alrt           ${PKG_CONFIG_SYSTEM_LIBRARY_PATH}${R_ARCH}/libR.dll.a

# libR.pc # by Installed R on cygwin.  From Cygwin manually provided to Msys.
# cat "libR.pc" | sed "s|R_HOME|${R_HOME}|" | sed "s|R_ARCH|${R_ARCH}|" | sed "s/rversion/${rversion}/
ls -alrt ${MSYSTEM_PREFIX}/lib/pkgconfig/libR.pc
ls -alrt             ${LIBDIR}/pkgconfig/libR.pc
ls -alrt        ${PG_HOME}/lib/pkgconfig/libR.pc

echo "Contents of libR.pc"
cat      ${MSYSTEM_PREFIX}/lib/pkgconfig/libR.pc

echo "pkg-config --cflags --libs libR"
pkg-config --cflags --libs libR
# -I/c/RINSTALL/include -fopenmp -L/c/RINSTALL/bin/x64 -L/c/RINSTALL/lib/x64 -lR


# mkdir     "${PG_HOME}/contrib"
# mkdir     "${PG_HOME}/contribplr"
# cp -R   * "${PG_HOME}/contribplr"
# pushd     "${PG_HOME}/contribplr"
# 
# mv  meson.build __meson.build.ROOT_CONTRIB_METHOD.HIDDEN
# mv _meson.build   meson.build
# mv _meson_options.txt meson_options.txt
# 
# echo "STANDALONE meson.build"
# cat meson.build
# echo "STANDALONE meson_options.txt"
# cat meson_options.txt
# 
# meson setup --prefix="${PG_HOME}/contrib/plr" -Dbuildtype=release  -Db_pie=true -DR_HOME="${R_HOME}" -DPG_HOME="${PG_HOME}" ../contrib/plr --wipe
# meson setup --prefix="${PG_HOME}/contrib/plr" -Dbuildtype=release  -Db_pie=true -DR_HOME="${R_HOME}" -DPG_HOME="${PG_HOME}" ../contrib/plr --reconfigure
# meson setup --prefix="${PG_HOME}/contrib/plr" -Dbuildtype=release  -Db_pie=true -DR_HOME="${R_HOME}" -DPG_HOME="${PG_HOME}" ../contrib/plr --wipe
# meson setup --prefix="${PG_HOME}/contrib/plr" -Dbuildtype=release  -Db_pie=true -DR_HOME="${R_HOME}" -DPG_HOME="${PG_HOME}" ../contrib/plr --reconfigure
# rm -Rf           ../contrib/plr                                             
# meson setup --prefix="${PG_HOME}/contrib/plr" -Dbuildtype=release  -Db_pie=true -DR_HOME="${R_HOME}" -DPG_HOME="${PG_HOME}" ../contrib/plr
# 
# meson compile -C ../contrib/plr  -v
# 
# initdb -D data
# pg_ctl -D data -l logfile -w start
# 
# psql -d postgres                 -c "SELECT version();"
# psql -d postgres                 -c "SELECT current_setting('server_version_num') "server_version_num";"
# "${PKGLIBDIR}/pgxs/src/test/regress/pg_regress" --bindir="${BINDIR}" --dbname=pl_regression plr bad_fun opt_window do out_args plr_transaction opt_window_frame parallel || (cat regression.diffs && false)
# 
# meson test    -C ../contrib/plr --list
# meson test    -C ../contrib/plr "plr:regress" -v || (cat ../contrib/plr/results/plr.out.diff)
# 
# pg_ctl -D data -l logfile -w stop
# 
# popd # from "${PG_HOME}/contribplr"
#

PKG_CONFIG_PATH and PKG_CONFIG_SYSTEM_LIBRARY_PATH


# PKG_CONFIG_DEBUG_SPEW (NO OUTPUT)
# If set, causes pkg-config to print all kinds of debugging information and report all errors.
# I managed to get detailed debug info for pkg-config and it looks like it initializes itself differently
# https://stackoverflow.com/questions/29848761/how-pkg-config-decides-which-look-up-path-to-add-by-default
#
# pkg-config Environment Variables
# https://www.msys2.org/docs/pkgconfig/
# By default
# PKG_CONFIG_PATH - e.g. /ucrt64/lib/pkgconfig:/ucrt64/share/pkgconfig
# PKG_CONFIG_SYSTEM_INCLUDE_PATH - e.g. /ucrt64/include
# PKG_CONFIG_SYSTEM_LIBRARY_PATH - e.g. /ucrt64/lib
# export
# declare -x PKG_CONFIG_PATH="/ucrt64/lib/pkgconfig:/ucrt64/share/pkgconfig"
# declare -x PKG_CONFIG_SYSTEM_INCLUDE_PATH="/ucrt64/include"
# declare -x PKG_CONFIG_SYSTEM_LIBRARY_PATH="/ucrt64/lib"
#
# AnonymousUser@ANONYMOUSU UCRT64 ~
# # pkg-config --debug --cflags --libs libXYZ 2>&1 | grep "pkgconf_pkg_scan_dir" | grep "scanning dir" | cut -d " " -f 5- | sed "s|\[||g" | sed "s|\]||g" | tr '\n' ':'
# C:/msys64/ucrt64/lib/pkgconfig:C:/msys64/ucrt64/bin/../lib/pkgconfig
# 
#
# This file describes pkg-config for "native" Win32. 
# (On Cygwin, pkg-config builds fine right out of the box. 
# Cygwin is just another Unix variant, as far as pkg-config is concerned.)
#
# [From the "directory pkg-config being run from, ] It then 
# adds the "lib" and "share" subdirectories to the pkg-config search path
# unless PKG_CONFIG_LIBDIR is set.
#
# https://github.com/tpn/pkg-config/blob/master/README.win32
# 
# No usefuel talk here
# https://github.com/tpn/pkg-config/blob/master/README
# 
# PKG_CONFIG_PATH
#   list of directories to search for .pc files. 
#   The default directory will always be searched after searching the path; 
#   the default is libdir/pkgconfig:datadir/pkgconfig 
#   where 
#   libdir is the libdir where pkg-config 
#   and 
#   datadir is the datadir where pkg-config was installed.
# 
# PKG_CONFIG_SYSROOT_DIR
#    usefull when crosscompiling 
# PKG_CONFIG_LIBDIR
#   Replaces the default pkg-config search directory.
# https://linux.die.net/man/1/pkg-config
# 
# BIG LIST of ENVIRONMENT variables - BRIEF
# 
# PKG_CONFIG_PATH
#   List of secondary directories where ‘.pc’ files are looked up.
# PKG_CONFIG_LIBDIR
#   List of primary directories where ‘.pc’ files are looked up.
# PKG_CONFIG_SYSTEM_INCLUDE_PATH
#   List of paths that are considered system include paths by the toolchain. This is a pkgconf-specific extension.
# PKG_CONFIG_SYSTEM_LIBRARY_PATH
#   List of paths that are considered system library paths by the toolchain. This is a pkgconf-specific extension.
# https://manpages.debian.org/trixie/pkgconf/pkg-config.1.en.html
# 
# BIG LIST of ENVIRONMENT variables - DETAILED
#
# PKG_CONFIG_SYSTEM_LIBRARY_PATH
#   A path variable containing system directories searched by the linker.
#   This is normally /usr/lib:/lib but is dependent on the pkg-config build 
#   and can contain other directories such as /usr/lib64.
# https://manpages.debian.org/testing/pkg-config/pkg-config.1.en.html

```