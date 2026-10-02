TRYING - seems "-t" means a file
Reads OS env variable $CODECOV_TOKEN
```
export CODECOV_TOKEN=${{ secrets.CODECOV_TOKEN }}
bash <(curl -s https://codecov.io/bash)
```


```
The -fno-omit-frame-pointer flag is a compiler option for GCC and Clang
-fno-omit-frame-pointer

--enable-cassert is a compilation flag used during the ./configure 
stage when building PostgreSQL from source code. 
[1] (https://stackoverflow.com/questions/7702194/how-can-build-postgresql-with-lock-debug-enabled), 
[2] (https://wiki.postgresql.org/wiki/Developer_FAQ)
It is used to turn on internal macro-level assertion checks (USE_ASSERT_CHECKING) throughout the database server engine
```


```
2015
----

You should be able to specify only --coverage on the command line 
when compiling and linking.

According to man gcc:

The option is a synonym for 
-fprofile-arcs -ftest-coverage (when compiling) and -lgcov (when linking).
```



```
-fprofile-arcs
When the compiled program exits it saves this data to a file called auxname.gcda 

--coverage
-coverage
  This option is used to compile and link code instrumented for coverage analysis.

  The options -coverage and --coverage are equivalent; 
  both are a synonym for -fprofile-arcs -ftest-coverage (when compiling) and -lgcov (when linking). 

  Link your object files with -lgcov or -fprofile-arcs (the latter implies the former).

  For test coverage analysis, use gcov to produce human readable information from the .gcno and .gcda files.

-fprofile-arcs

-ftest-coverage
Each source file’s note file is called auxname.gcno

https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html

--coverage
Link your object files with -lgcov or -fprofile-arcs (the latter implies the former).

The option is a synonym for -fprofile-arcs -ftest-coverage (when compiling) and -lgcov (when linking). 

https://gcc.gnu.org/onlinedocs/gcc-8.2.0/gcc/Instrumentation-Options.html
```


Example of `genhtml` in Action (I did not use.)
```
AnonymousUser@ANONYMOUSU UCRT64 /c/PGSOURCE_plr
$ genhtml --show-details --legend --output-directory=coverage --title=PostgreSQL --num-spaces=4 --prefix=./src/ $(find . -name lcov.info -print)
Reading data file ./lcov.info
Found 16 entries.
Using user-specified filename prefix "./src"
Writing .css and .png files.
Generating output.
Processing file C:\PGINST~1\include\POSTGR~1\server\funcapi.h
Processing file C:\PGINST~1\include\POSTGR~1\server\varatt.h
Processing file C:\PGINST~1\include\POSTGR~1\server\postgres.h
Processing file C:\PGINST~1\include\POSTGR~1\server\access\tableam.h
Processing file C:\PGINST~1\include\POSTGR~1\server\access\htup_details.h
Processing file C:\PGINST~1\include\POSTGR~1\server\access\tupdesc.h
Processing file C:\PGINST~1\include\POSTGR~1\server\nodes\nodes.h
Processing file C:\PGINST~1\include\POSTGR~1\server\storage\itemptr.h
Processing file C:\PGINST~1\include\POSTGR~1\server\storage\block.h
Processing file C:\PGINST~1\include\POSTGR~1\server\utils\palloc.h
Processing file C:\PGSOURCE_plr\pg_backend_support.c
Processing file C:\PGSOURCE_plr\pg_rsupport.c
Processing file C:\PGSOURCE_plr\pg_conversion.c
Processing file C:\PGSOURCE_plr\pg_userfuncs.c
Processing file C:\PGSOURCE_plr\plr.c
Processing file C:\msys64\ucrt64\include\stdlib.h
Writing directory view page.
Overall coverage rate:
  lines......: 33.7% (787 of 2332 lines)
  functions..: 49.3% (67 of 136 functions)
```

installs


PG ./configure
```
GCOV
LCOV
GENHTML
```

Msys
```
UCRT64
-gcc  (gcov executable)  (libgcov library)
CLANGARM64 uses llvm-cov.exe
-llvm-tools
  mingw-w64-clang-aarch64-llvm-tools (contains the llvm-cov executable)
-lcov (lcov and genhtml execututables)
  mingw-w64-ucrt-x86_64-lcov
  mingw-w64-clang-aarch64-lcov
```

Cygwin
```
-gcc (gcov executable) (libgcov library)
(no lcov available - would need to compile from source)
```

Ubuntu
```
# actually just "gcov" executable
sudo apt-get install -qq gcc -y
# actually just libgcov library in ( libgcc-XY-dev )
sudo apt-get install -qq build-essential -y
# meson setup (for ninja) - WARNING Need gcovr or lcov/genhtml to generate any coverage reports
# lcov and genhtml
sudo apt-get install -qq lcov -y
# gcovr required for "coverage-text AND coverage-xml"
sudo apt-get install -qq gcovr -y
# https://mesonbuild.com/Feature-autodetection.html
https://launchpad.net/ubuntu/+source/gcovr
```

```
    LLVM/Clang vs. GCC:
      Solution: Use 
        llvm-cov gcov 
        or 
        grcov instead.
```

Popular gcov arguements (UNTRIED)
`--preserve-paths --branch-probabilities`

```
.gcno File
Generation: It is created during the compilation phase 
when the 
  -ftest-coverage 
option is used with GCC.

.gcda File
Generation: It is created when the program is executed, 
  provided the object files were compiled with the -fprofile-arcs option.
```

ls -alrt -R "${PG_SOURCE}"
The "build" location ...
```
  runner@runnervmgx7h7:/usr/local/pgsql/contribplr$ ls -alrt /usr/local/pgsql/contrib/plr
  total 10536
  drwxrwxrwx 3 root   root       4096 Aug 31 22:57 ..
  -rw-r--r-- 1 runner runner       92 Aug 31 22:57 .gitignore
  -rw-r--r-- 1 runner runner      108 Aug 31 22:57 .hgignore
  -rw-r--r-- 1 runner runner     5626 Aug 31 22:57 build.ninja
  -rw-r--r-- 1 runner runner     2795 Aug 31 22:57 compile_commands.json
  drwxr-xr-x 2 runner runner     4096 Aug 31 22:57 meson-private
  drwxr-xr-x 2 runner runner     4096 Aug 31 22:57 meson-info
  drwxr-xr-x 2 runner runner     4096 Aug 31 22:57 plr.so.p  (DIRECTORY HERE of .gcno and .gcda files)
  -rw-r--r-- 1 runner runner    24708 Aug 31 22:57 .ninja_deps
  -rwxr-xr-x 1 runner runner 10708360 Aug 31 22:57 plr.so
  -rw-r--r-- 1 runner runner      409 Aug 31 22:57 .ninja_log
  drwxr-xr-x 6 runner runner     4096 Aug 31 22:57 .
  drwxr-xr-x 2 runner runner     4096 Aug 31 23:37 meson-logs
  runner@runnervmgx7h7:/usr/local/pgsql/contribplr$
```

Ubuntu build "PG and PLR" from source.  
Location of .gcno and .gcda files ...

directory
`${{ env.PGSOURCE }}/build/contrib/plr/plr.so.p`

find ls -alrt -R ${PG_SOURCE}
```
/PGSOURCE/build/contrib/plr/plr.so.p:
total 552
-rw-r--r-- 1 runner runner  18106 Sep 14 02:28 pg_backend_support.c.gcno
-rw-r--r-- 1 runner runner  21744 Sep 14 02:28 pg_userfuncs.c.gcno
-rw-r--r-- 1 runner runner 104141 Sep 14 02:28 pg_conversion.c.gcno
-rw-r--r-- 1 runner runner  22992 Sep 14 02:28 pg_backend_support.c.o
-rw-r--r-- 1 runner runner  30576 Sep 14 02:28 pg_userfuncs.c.o
-rw-r--r-- 1 runner runner  67891 Sep 14 02:28 plr.c.gcno
-rw-r--r-- 1 runner runner  32796 Sep 14 02:28 pg_rsupport.c.gcno
-rw-r--r-- 1 runner runner  40336 Sep 14 02:28 pg_rsupport.c.o
-rw-r--r-- 1 runner runner  79824 Sep 14 02:28 plr.c.o
-rw-r--r-- 1 runner runner  87856 Sep 14 02:28 pg_conversion.c.o
drwxr-xr-x 3 runner runner   4096 Sep 14 02:28 ..
drwxr-xr-x 2 runner runner   4096 Sep 14 02:29 .
-rw------- 1 runner runner   1368 Sep 14 02:29 pg_userfuncs.c.gcda
-rw------- 1 runner runner   2448 Sep 14 02:29 pg_rsupport.c.gcda
-rw------- 1 runner runner   1324 Sep 14 02:29 pg_backend_support.c.gcda
-rw------- 1 runner runner   6008 Sep 14 02:29 plr.c.gcda
-rw------- 1 runner runner   7456 Sep 14 02:29 pg_conversion.c.gcda
```

```
# Tokenless uploading is unsupported. (SEEN AUG 2026)
# https://github.com/codecov/codecov-action
#
# Know the repository token CODECOV_TOKEN
# https://app.codecov.io/gh/USERNAME/plr/config/general
#
# Add the repository token to be a Github secret called CODECOV_TOKEN
# https://github.com/USERNAME/plr/settings/secrets/actions
```

Uploading with token is now not required. (DID NOT WORK)
You can upload without a token. 
Contact your admins to manage the global upload token settings.
https://app.codecov.io/gh/AndreMikulec/plr/config/general



Three(3) changes over the years
1. ` bash <(curl -s https://codecov.io/bash)` TOKENLESS always fails
2. ` bash <(curl -s https://codecov.io/bash)` TOKEN always failes
3. ` bash <(curl -s https://codecov.io/bash)` codecov.io NOW WANT THE USER to run something\somone to generate the .info trace file
4. Prefer that thei Github Action is used instead of the bash method

Extracted as "not working"
Two(2) OTHERS that could of/should of worked

`gcov` could not read a C file correctly.
```
# Uploads code coverage to codecov.io
- name: Gather (any) .gcno with .gcda files, and Then Submit to codecov.io
  # NOT "two(2) consecutive digits"
  if: ${{ env.PGfromSource == 'true' }}
  run: |
    set -x -v -e
    echo "Upload to codecov.io of PL/R from Postgres from source ..."
    # gcc flag "--coverage" produce .gcno and .gcna (required) files here.
    bash <(curl -s https://codecov.io/bash) -t ${{ secrets.CODECOV_TOKEN }} -s ${{ env.PG_SOURCE }}/build/contrib/plr/plr.so.p -n bash-plr-C-files-coverage-reports
    # # UNTRIED
    # #
    # # FAILED: [code=1] meson-internal__coverage-xml
    # # (WARNING) Unrecognized GCOV output for /PGSOURCE/src/backend/utils/adt/numeric.c
    # # (ERROR) Exiting because of parse errors.
    # # You can run gcovr with --gcov-ignore-parse-errors
    #
    # # Ninja produced the (PG and PLR) from source C files coverage.xml (gcov or lcov/genhtml)
    # # gcovr required for "coverage-text AND coverage-xml"
    # # https://mesonbuild.com/Feature-autodetection.html
    # meson coverage location (not used)
    # bash <(curl -s https://codecov.io/bash) -t ${{ secrets.CODECOV_TOKEN }} -f ${{ env.PG_SOURCE }}/build/meson-logs/coverage.xml -n bash-plr-Ninja-coverage.xml-report
```


31.5.2. Coverage with Meson #
A typical workflow looks like this:
```
meson setup -Db_coverage=true ... OTHER OPTIONS ... builddir/
meson compile -C builddir/
meson test -C builddir/
cd builddir/
ninja coverage-html
Then point your HTML browser to ./meson-logs/coveragereport/index.html.

  ** gcovr required for "coverage-text AND coverage-xml"
 
Coverage reports can then be produced simply by calling 
e.g. 
  meson compile coverage-xml. 
As a convenience, a high-level coverage target is also generated 
  which will produce all 3 coverage report  types, if possible.

```
PG 18 docs
https://www.postgresql.org/docs/current/regress-coverage.html

(Not sure if codecov.io CAN ACCEPT THIS FORM?!)
For xml, ninja needs `gcovr` (`gcovr` failed)
`ninja  -C builddir coverage-xml  -v`


`ninja` failed because of a `gcov` error.  I did not have way to send flags or environment variables.
```
# # UNTRIED
# #
# # FAILED: [code=1] meson-internal__coverage-xml
# # (WARNING) Unrecognized GCOV output for /PGSOURCE/src/backend/utils/adt/numeric.c
# # (ERROR) Exiting because of parse errors.
# # You can run gcovr with --gcov-ignore-parse-errors
#
# Ninja coverage.xml is expected to be in build/meson-logs/coverage.xml
- name: Upload the (PG and PLR) from source C files Ninja coverage.xml Report to Codecov
  # NOT "two(2) consecutive digits"
  if: ${{ env.PGfromSource == 'true' }}
  uses: codecov/codecov-action@v7
  with:
    verbose: true
    name: plr-Ninja-coverage.xml-report
    disable_search: true
    # gcovr required for "coverage-text AND coverage-xml"
    # https://mesonbuild.com/Feature-autodetection.html
    files: ${{ env.PG_SOURCE }}/build/meson-logs/coverage.xml
    # Tokenless uploading is unsupported. (SEEN SEP 2026)
    # This assumes that you've set your Codecov token inside Settings > Secrets as CODECOV_TOKEN.
    # https://github.com/codecov/codecov-action
    token: ${{ secrets.CODECOV_TOKEN }} 
```

"PG and PLR" from source compilation. NOTHING to do AFTER.
`meson setup -Db_coverage=true  -Dc_args="-O0" -Dcpp_args="-O0" -Dc_link_args="-O0" -Dcpp_link_args="-O0"`
WORKS on Ubuntu.
Crashes PG on Windows;  first database regession test 4 of 8 test work. 2nd test 1 of 8 tests work.
Therefore, this is only implemented on Ubuntu "PG and PLR" from source compilation.

```
Local coverage report may be achieved by:

1. Installing Postgres with --enable-coverage flag
2. Building the extension against the Postgres installation and it's pg_config
3. Adding and calling target from the extension's Makefile

coverage: 
lcov -d . -c -o lcov.info
genhtml --show-details --legend --output-directory=coverage --title=PostgreSQL --num-spaces=4 --prefix=./src/ `find . -name lcov.info -print`

Credits go to Ronan Dunklau from pgxn-users mailing list
Ronan Dunklau from pgxn-users mailing list -- How to run coverage report on a Postgres extension

    CodeCoverage
    https://wiki.postgresql.org/wiki/CodeCoverage

    It uses gcov together with gcc 
      to generate the statistics, 
    and the lcov suite 
      to create the html report. 

    you run configure with --enable-coverage 
    and after building 
    and running tests, 
    you do 
      make coverage. 
        The process generates data files in the same directories as source & object files 
        and produces a coverage directory at the top level 
          with the html files
    
https://man.archlinux.org/man/lcov.1.en
  lcov - lcov documentation
  The lcov tracefile (“.info” file)
```


Repository YAML
```
Each repository may have their own unique Codecov YAML. 
The contents of the Repository YAML are stored in a file, 
checked into git/hg within the root of your repo.

Can I name the file .codecov.yml?
Yes, you can name the file 
  codecov.yml or 
  .codecov.yml. 
However, the file must still be located in the 

  repository root, 
  dev/, or 
  .github/ directories
```
codecov.yml



This works (PG and PLR) from source
`lcov` is a PERL wrapper over `gcov`
`lcov` produces a `trace` file that codecov.io can read.
```
meson test -C build -v --print-errorlogs --setup running --suite plr-running

lcov --capture --directory build/contrib/plr/plr.so.p -o ${GITHUB_WORKSPACE}/coverage.info
```

Bad Location example
```
AnonymousUser@ANONYMOUSU UCRT64 /c/PGSOURCE_plr
$ lcov -d . -c -o lcov.info
Capturing coverage data from .
Found gcov version: 16.2.0
Using intermediate gcov format
Using JSON module JSON::PP
Scanning . for .gcda files ...
Found 5 data files in .
Processing pg_backend_support.gcda
Processing pg_conversion.gcda
Processing pg_rsupport.gcda
Processing pg_userfuncs.gcda
Processing plr.gcda
Finished .info-file creation
```

NOT PERSONAL TOKEN, instead use the codecov.io gh repository CODECOV_TOKEN.
Next, make this token SECRET in my gh repository.
https://app.codecov.io/gh/AndreMikulec
```
Codecov token
API access token
Personal API token
<saved> KP2
Make sure to copy your token now. you won`t be able to see it again.
```

With this
```
    # .gcno files are generated at compile time 
    # .gcda (gcov data) files are generated at runtime
    # I USED "lcov" (that uses gcov) to create the coverage.info trace file (that is what it wants)
    - name: From "source PG and PLR" Upload the PLR C files coverage.info report to Codecov
      # NOT "two(2) consecutive digits"
      if: ${{ env.PGfromSource == 'true' && fromJSON(inputs.caller_event_name) != 'schedule' }}
      uses: codecov/codecov-action@v7
      with:
        verbose: true
        disable_search: true
        files: coverage.info
        name: plr-C-files
        # Tokenless uploading is unsupported. (SEEN SEP 2026)
        # This assumes that you've set your Codecov token inside Settings > Secrets as CODECOV_TOKEN.
        # https://github.com/codecov/codecov-action
        token: ${{ secrets.CODECOV_TOKEN }} 

```