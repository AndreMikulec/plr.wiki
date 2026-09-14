AUG/SEP 2026

Other things needed to do.
```
Postgres server as a library
2025-12-09
hello@davidv.dev
```
https://blog.davidv.dev/posts/postgres-library/



In compilation, leave ".o" object files behind
`-Dc_args="-save-temps"`


(I have read and limited tried.)
Yes. To combine all .o object files in the current directory into a static library .a:
```
ar rcs libmylib.a *.o

r — insert/replace object files
c — create the archive
s — create/update the symbol index needed by the linker 
M
man7.org

For example:

ar rcs libfoo.a *.o

Then link it with:

gcc main.o -L. -lfoo -o myprogram

If your .o files are in subdirectories, you can use:

THIS_ONE
find . -name '*.o' -print0 | xargs -0 ar rcs libfoo.a

find  postgres/build/src -name '*.o' -print0 | xargs -0 ar rcs ${PG_PATH}/lib/postgres.a

To see what's inside:

ar t libfoo.a
```
```
find  postgres/build/src/backend/postgres_lib.a.p -name '*.o' -print0 | xargs -0 ar rcs ${PG_HOME}/lib/libpostgres.a
```