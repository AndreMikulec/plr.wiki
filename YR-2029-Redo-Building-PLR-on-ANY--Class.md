
For one code-base "Windows and Nix" and not two (or three),
convert Matrix Variables Powershell to Bash. (mini-Powershell is not available on MacOS)
(If CONVERTING vs STARTING from NEW)
[ ] DONE


meson_options.txt Only input to meson.build
```
(exact abolute path-file)
PG_CONFIG_EXE
R_RSCRIPT_EXE
```

Variables on Top
```
More context the variables
More variables with context
```

Steps - refactorable/combinable
InDirect(Logic) - e.g. smart[er] defaults
```
Matrix Vars - __Direct
Matrix Vars - InDirect(Logic)

Matrix Vars - Windows OS __Direct
Matrix Vars - Windows OS InDirect(Logic)

Matrix Vars - Linux OS - Ubuntu - __Direct
Matrix Vars - Linux OS - Ubuntu - x86x64 and ARM Archs - __Direct
Matrix Vars - Linux OS - Ubuntu - RISC5 - __Direct
Matrix Vars - Linux OS - Ubuntu - InDirect(Logic)
```

Variables with Three(3) to four(4) words; much context.
```
DetectedOSVersion    "17"    "18"   "notset" "failed"
didOSDetectVersion   "false" "true" "notset" "failed"
VersionProvidedByUser
VersionRequestedByUser
didUserProvideVersion
Rversion: repo
(conditional variables.  This works well).
RversionRepoVersion: 18
```

Prefer POSIX shell over bash shell
```
(Prefer EXISTENCE, simplicity and safety.)`
Bash Supported now,everywhere, ... in the future?
powershell for linux risc-v ?
```

Gemini AI ...
```
powershell for linux risc-v
---------------------------

Running PowerShell natively on a Linux RISC-V (riscv64) system is not officially supported yet, 
because PowerShell depends on the Microsoft .NET runtime, 
which is still missing 
  official, production-ready linux-riscv64 tier-1 builds 
  and 
  precompiled distribution packages.
  
Is is going to be supported, if they say "yes", then "when" and "how much"?
```

```
Prefere "tried and kept" over "untried(too new and or volitile) and abandoned(not adapting)".
bash shell v windows powershell (pros and cons of each)
v windows command prompt
```

When something does not work, then get a bigger hammer. 
```
What can execute an executable? powershell?
```
What can run a process in the background
```
bash
```

What can display output to the screen?
What can display output to the screen when running something not in the OS native shell?
See my other `small shell programs` on this topic.
```
  . initialize.sh # uname extractions
  . GITHUB_WORKSPACE_POSIX_path_garantee.sh
  echo "GITHUB_WORKSPACE_POSIX: ${GITHUB_WORKSPACE_POSIX}"

  . PG_HOME_POSIX_path_path_garantee.sh
  echo "PG_HOME_POSIX: ${PG_HOME_POSIX}"

  . R_HOME_POSIX_pathgarantee.sh
  echo "R_HOME_POSIX: ${R_HOME_POSIX}"
```
```
env:
  PGUSER=postgres
  PGDATABASE=postgres

CARRIED_POSIX_PATH
CARRIED_POSIX_PG_HOME
CARRIED_POSIX_PG_SOURCE
CARRIED_POSIX_R_HOME
CARRIED_POSIX_GITHUB_WORKSPACE

entry on widowss
POSIX_PG_PATH

STEP_GITHUB_WORKSPACE
```

Setting Environment variables (maybe I will stick with `notset/false/true`)?

YES
```
AnonymousUser@ANONYMOUSU ~
$ export IS_WINDOWS=1

AnonymousUser@ANONYMOUSU ~
$ if [ "${IS_WINDOWS}" !=  "" ]; then echo FOUND; fi
FOUND

AnonymousUser@ANONYMOUSU ~
$ unset IS_WINDOWS

AnonymousUser@ANONYMOUSU ~
$ if [ "${IS_WINDOWS}" !=  "" ]; then echo FOUND; fi

AnonymousUser@ANONYMOUSU ~
```


MAYBE - method
```
AnonymousUser@ANONYMOUSU ~
$ export IS_WINDOWS=1

AnonymousUser@ANONYMOUSU ~
$ if [ "${IS_WINDOWS}" -eq 1 ]; then echo FOUND; fi
FOUND

AnonymousUser@ANONYMOUSU ~
$ if [ "${IS_WINDOWS}" -eq 0 ]; then echo FOUND; fi

AnonymousUser@ANONYMOUSU ~
$ if [ ${IS_WINDOWS} -eq 1 ]; then echo FOUND; fi
FOUND

AnonymousUser@ANONYMOUSU ~
$ if [ ${IS_WINDOWS} -eq 0 ]; then echo FOUND; fi
```


NO - method
```
AnonymousUser@ANONYMOUSU ~
$ if [ ${IS_WINDOWS} ]; then echo FOUND; fi
FOUND

AnonymousUser@ANONYMOUSU ~
$ export IS_WINDOWS=0

AnonymousUser@ANONYMOUSU ~
$ if [ ${IS_WINDOWS} ]; then echo FOUND; fi
FOUND (wrong answer)
```


Other SMALL Helper Programs
Custom meson.build installer/zipper/archiver/releaser
1. See PG/meson.build
2. See Python `bindist` installer in https://github.com/orafce/orafce/blob/aec025fafa7862c08722239e614b9bbd959a45c9/meson.build
(okbob - Pavel Stehule - PostgreSQL developer )

Make these words consistent everywhere.
compilerClass is `MINGW` not MSYS2  (MSYS2 is Cygwin or `__CYGWIN__`)

bash brace expansion
```
Rscript --vanilla -e ...
$ echo r_{"bin","doc","etc","include","modules"}dir
r_bindir r_docdir r_etcdir r_includedir r_modulesdir
```
```
? R.home
R.home(component = "home")
component	
"home" gives the R home directory, 
other known values are 
"bin", "doc", "etc", "include", "modules" and "share" 
giving the paths to the corresponding parts of an R installation
```
PG brace expansion
pg_config --`variable name`
```
$ echo PG_{BINDIR,PKGINCLUDEDIR}
PG_BINDIR PG_PKGINCLUDEDIR
```



SEE KEPT at "msi_amd_1_C_msys64_home_AnonymousUser_.bash_profile"
```
############################
# BEGINNING OF .bash_profile


# To see my loaded functions
# declare -F
# compgen -A function


# install_function_posix_path
# By Andre Mikulec in 2026
#
# install ...
# install_function_posix_path
# 
# usage ...
# export R_HOME="$(posix_path "C:\RINSTALL")"
# echo "R_HOME: ${R_HOME}"
# # R_HOME: /c/RINSTALL
#
# Note,  
# On non-Windows machines, never exist the forms, "C:\RINSTALL" nor "C:/RINSTALL". 
# Non-Windows machines do not have any function to translate those forms.
# So, on those machines, do not try to call posix_path upon arguments of those Windows forms.
# But, despite, if calling, then the second leg below, STILL tries to make a posix path
#
install_function_posix_path() {
  if [ $(cygpath --version 1>/dev/null 2>&1 && echo 0) ]
  then
    posix_path() {
      echo "$(cygpath "$(cygpath -wl "$1")")"
    }
  else
    posix_path() {
      echo "$1" | sed "s/://" | sed "s/\\\\/\//g" |  sed -E "s/^([A-Za-z])/\/\L\1/"
    }
  fi
}


# install_function_echo_env_var
# By Andre Mikulec in 2026
# indirect parameter expansion 
# 
# echo_env_var "R_HOME"
# # R_HOME: /c/RINSTALL
#
install_function_echo_env_var() {
  echo_env_var() {
    local ENVVAR="$1"
    echo "${ENVVAR}: ${!ENVVAR}"
  }
}


# set_posix_path
# By Andre Mikulec in 2026
# 
# install ...
# install_function_echo_env_var
# install_function_posix_path
# install_function_set_posix_path
#
# usage ...
# set_posix_path "R_HOME" "C:\RINSTALL"
# # R_HOME: /c/RINSTALL
#
install_function_set_posix_path() {
  set_posix_path () {
    local ENVVAR="$1"
    local ENVVAL="$2"
    local RESULT="$(posix_path "${ENVVAL}")"
    export "${ENVVAR}"="${RESULT}"
    echo_env_var "${ENVVAR}"
  }
}



# set_PKG_CONFIG_PATH
# By Andre Mikulec in 2026
# 
# install ...
# install_function_echo_env_var
# install_function_posix_path
# install_function_set_posix_path
# install_function_set_PKG_CONFIG_PATH
#
# usage ...
# set_PKG_CONFIG_PATH
#
# # uname -o
# # Msys                    -- PKG_CONFIG_PATH: /ucrt64/lib/pkgconfig (if env var PKG_CONFIG_PATH had been empty.)
# # Cygwin                  -- PKG_CONFIG_PATH: /usr/lib/pkgconfig
# # GNU\Linux Debian\Ubuntu -- PKG_CONFIG_PATH: /usr/local/lib/pkgconfig
#
# How pkg-config decides which look up path to add by default?
# 2015
# https://stackoverflow.com/questions/29848761/how-pkg-config-decides-which-look-up-path-to-add-by-default
#
install_function_set_PKG_CONFIG_PATH() {
  set_PKG_CONFIG_PATH() {
    if [ "${PKG_CONFIG_PATH}" == "" ]
    then
      # for ITEM in $(pkg-config --debug --cflags --libs libXYZ 2>&1 | grep "pkgconf_pkg_scan_dir" | \
      #   grep "scanning dir" | cut -d " " -f 5- | sed "s|\[||g" | sed "s|\]||g");
      # do
      #   set_posix_path "PKG_CONFIG_PATH" "$(cygpath "$(cygpath -wl "${ITEM}")")"
      #   # just need the first item
      #   break
      # done
      # just need the first item
      set_posix_path "PKG_CONFIG_PATH" "$(echo "$(pkg-config --variable pc_path pkg-config)" |  grep -o "^[^:]*")"
    else
      # just need the first item
      set_posix_path "PKG_CONFIG_PATH" "$(echo "${PKG_CONFIG_PATH}" |  grep -o "^[^:]*")"
    fi
  }
}



# set_PKG_CONFIG_SYSTEM_LIBRARY_PATH
# By Andre Mikulec in 2026
# 
# install ...
# install_function_echo_env_var
# install_function_posix_path
# install_function_set_posix_path
# install_function_set_PKG_CONFIG_SYSTEM_LIBRARY_PATH
#
# usage ...
# set_PKG_CONFIG_SYSTEM_LIBRARY_PATH
#
# uname -o
# Cygwin                  -- PKG_CONFIG_SYSTEM_LIBRARY_PATH: /usr/lib
# Msys                    -- PKG_CONFIG_SYSTEM_LIBRARY_PATH: /ucrt64/lib
# GNU/Linux Debian/Ubuntu -- PKG_CONFIG_SYSTEM_LIBRARY_PATH: /usr/local/lib
#
install_function_set_PKG_CONFIG_SYSTEM_LIBRARY_PATH() {
  set_PKG_CONFIG_SYSTEM_LIBRARY_PATH() {
    if [ "${PKG_CONFIG_SYSTEM_LIBRARY_PATH}" == "" ]
    then
      if [ $(ldconfig --version 1>/dev/null 2>&1 && echo 0) ]
      then
        for ITEM in $(ldconfig -v 2>/dev/null | grep -v "^\s" | cut -d ":" -f 1 | grep "local");
        do
          set_posix_path "PKG_CONFIG_SYSTEM_LIBRARY_PATH" "${ITEM}"
          # just need the first item
          break
        done
        if [ "${ITEM}" == "" ]
        then
          echo "Can not find a PKG_CONFIG_SYSTEM_LIBRARY_PATH."
          exit 1
        fi
      else
        if [ -d "/usr/lib" ]
        then
          set_posix_path "PKG_CONFIG_SYSTEM_LIBRARY_PATH" "/usr/lib"
        else
          echo "Can not find a PKG_CONFIG_SYSTEM_LIBRARY_PATH."
          exit 1
        fi
      fi
    else
      # just need the first item
      set_posix_path "PKG_CONFIG_SYSTEM_LIBRARY_PATH" "$(echo "${PKG_CONFIG_SYSTEM_LIBRARY_PATH}" |  grep -o "^[^:]*")"
    fi
  }
}

install_function_echo_env_var
install_function_posix_path
install_function_set_posix_path
install_function_set_PKG_CONFIG_PATH
install_function_set_PKG_CONFIG_SYSTEM_LIBRARY_PATH

export ORIGINAL_PATH=${PATH}
echo_env_var "ORIGINAL_PATH"

export OLD_PATH=${PATH}
echo_env_var "OLD_PATH"

echo_env_var "PATH"

# Note, includedir-server needs an underscore(_) in the resulting variable name
for ITEM in libdir bindir pkglibdir;
do
  set_posix_path "$(echo "${ITEM}" | tr "[:lower:]" "[:upper:]")" "$(pg_config --"${ITEM}")"
done
set_posix_path "PG_HOME" "$(dirname "${BINDIR}")"

# GNU/Linux Debian/Ubuntu installation by a package
# /usr/lib/postgresql/[version]/bin
# ls -alrt /usr/lib/postgresql/18/bin

export PG_PATHS="${BINDIR}:${LIBDIR}" # pg_config.exe postgres.exe # postgres.a
echo_env_var "PG_PATHS"

echo_env_var "ORIGINAL_PATH"
#
export OLD_PATH=${PATH}
echo_env_var "OLD_PATH"
#
export PATH="${PG_PATHS}:${PATH}"
echo_env_var "PATH"

# WIN32 postgres as a library libpostgres
echo "WIN32 Msys postgres provided LIBDIR postgres.a"
ls -alrt  ${LIBDIR}/libpostgres.a                    

echo "libpostgres.pc" # I created from libpq.pc (from the "WIN32 Msys postgres provided")
cat                  ${LIBDIR}/pkgconfig/libpq.pc |                                          sed "s/libpq/libpostgres/g" | sed "s/-lpq/-lpostgres/" 
cat                  ${LIBDIR}/pkgconfig/libpq.pc | sed "s|${MSYSTEM_PREFIX}|${PG_HOME}|g" | sed "s/libpq/libpostgres/g" | sed "s/-lpq/-lpostgres/" 
ls -alrt ${MSYSTEM_PREFIX}/lib/pkgconfig/libpostgres.pc
ls -alrt             ${LIBDIR}/pkgconfig/libpostgres.pc
ls -alrt        ${PG_HOME}/lib/pkgconfig/libpostgres.pc

set_PKG_CONFIG_PATH

ls -alrt             ${PKG_CONFIG_PATH}/libpostgres.pc
echo "Contents of libpostgres.pc"
cat                  ${PKG_CONFIG_PATH}/libpostgres.pc

echo "pkg-config --cflags --libs libpostgres"
pkg-config --cflags --libs libpostgres
# -lpostgres

echo "User supplied R_HOME"
set_posix_path "R_HOME" "C:\RINSTALL"
echo "User supplied R_ARCH"
set_posix_path "R_ARCH" "/x64"

# IMPORTANT for Msys interactive R or Rscript, 
#   the ${R_HOME}/bin${R_ARCH} must be in front or ONLY in the PATH
set_posix_path "R_PATHS" "${R_HOME}/bin${R_ARCH}"

echo_env_var "ORIGINAL_PATH"
#
export OLD_PATH=${PATH}
echo_env_var "OLD_PATH"
#
export PATH="${R_PATHS}:${PATH}"
echo_env_var "PATH"

echo "Verify running R_HOME"
# "l" long path protection
set_posix_path "R_HOME" "$(Rscript --vanilla -e "writeLines(R.home())")"
export rversion="$(Rscript --version | grep -oP "\d+[.]\d+[.]\d+")"
echo_env_var "rversion"

echo "R library"
ls -alrt ${R_HOME}/bin${R_ARCH}/R.dll

echo "Windows module definition file (.def) and R import library (.dll.a) created here in ${R_HOME}/bin${R_ARCH}"
# gendef  -         R.dll >     R.def
# dlltool --dllname R.dll --def R.def --output-lib libR.dll.a
ls -alrt ${R_HOME}/bin${R_ARCH}/R.def

set_PKG_CONFIG_SYSTEM_LIBRARY_PATH

# mkdir            ${PKG_CONFIG_SYSTEM_LIBRARY_PATH}${R_ARCH}
echo "WIN32 R import library moved to here ${PKG_CONFIG_SYSTEM_LIBRARY_PATH}${R_ARCH}/libR.dll.a"
# mv    libR.dll.a ${PKG_CONFIG_SYSTEM_LIBRARY_PATH}${R_ARCH}/libR.dll.a
ls -alrt           ${PKG_CONFIG_SYSTEM_LIBRARY_PATH}${R_ARCH}/libR.dll.a


# libR.pc # by Installed R on cygwin.  From Cygwin manually provided to Msys.
# cat "libR.pc" | sed "s|R_HOME|${R_HOME}|" | sed "s|R_ARCH|${R_ARCH}|" | sed "s/rversion/${rversion}/"
ls -alrt ${MSYSTEM_PREFIX}/lib/pkgconfig/libR.pc
ls -alrt             ${LIBDIR}/pkgconfig/libR.pc
ls -alrt        ${PG_HOME}/lib/pkgconfig/libR.pc
ls -alrt              ${PKG_CONFIG_PATH}/libR.pc

echo "Contents of libR.pc"
cat                   ${PKG_CONFIG_PATH}/libR.pc

echo "pkg-config --cflags --libs libR"
pkg-config --cflags --libs libR
# -I/c/RINSTALL/include -fopenmp -L/c/RINSTALL/bin/x64 -L/c/RINSTALL/lib/x64 -lR

echo "Next -- pushd     \"${PG_HOME}/contribplr\""
echo "Next -- rm -Rf              ../contrib/plr"
echo "Next -- meson setup"
echo "Next -- meson compile"
echo "Next -- pg_ctl -D data -l logfile -w start"
echo "Next -- meson test"

## END OF .bash_profile
#######################
```
```
## # mkdir     "${PG_HOME}/contrib"
## # mkdir     "${PG_HOME}/contribplr"
## # cp -R   * "${PG_HOME}/contribplr"
## pushd     "${PG_HOME}/contribplr"
## # 
## # mv  meson.build __meson.build.ROOT_CONTRIB_METHOD.HIDDEN
## # mv _meson.build   meson.build
## echo "STANDALONE meson.build"
## cat meson.build
## 
## # mv _meson_options.txt meson_options.txt
## echo "STANDALONE meson_options.txt"
## cat meson_options.txt
## 
## 
## # rm -Rf           ../contrib/plr
## # meson setup --prefix="${PG_HOME}/contrib/plr" -Db_pie=true -DR_HOME="${R_HOME}" -DPG_HOME="${PG_HOME}" -Db_coverage=true -Dc_args="-O0" -Dcpp_args="-O0" -Dc_link_args="-lgcov -O0" -Dcpp_link_args="-lgcov -O0" ../contrib/plr
## # meson setup --prefix="${PG_HOME}/contrib/plr" -Db_pie=true -DR_HOME="${R_HOME}" -DPG_HOME="${PG_HOME}" -Db_coverage=true ../contrib/plr
## 
## 
## # meson compile -C ../contrib/plr  -v
## #
## # initdb -D data
## # pg_ctl -D data -l logfile -w start
## # 
## # psql -d postgres                 -c "SELECT version();"
## # psql -d postgres                 -c "SELECT current_setting('server_version_num') "server_version_num";"
## # # "${PKGLIBDIR}/pgxs/src/test/regress/pg_regress" --bindir="${BINDIR}" --dbname=pl_regression plr bad_fun opt_window do out_args plr_transaction opt_window_frame parallel || (cat regression.diffs && false) 
## # 
## # meson test    -C ../contrib/plr --list
## # meson test    -C ../contrib/plr "plr:regress" -v || (cat ../contrib/plr/results/plr.out.diff)
## # 
## # pg_ctl -D data -l logfile -w stop
## #
## # popd # from "${PG_HOME}/contribplr"
## #
## # 
```


