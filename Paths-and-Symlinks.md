Absolute paths everywhere.  
`No relative switching; no "cd .." - can not pass ".." to Github Actions Expressions`

`No blind switching; push/pop - I can not tell where I previously came from "no peek."`

e.g. Know absolutely where I am aways.
````
cd ${PG_SOURCE}
export PG_SOURCE_CONFIG="${PG_SOURCE}/config"
cd ${PG_SOURCE_CONTRIB}
export PLR_SOURCE=${PG_SOURCE_CONTRIB}/plr
cd ${PLR_SOURCE}
```

BACK TO
Create a Symlink in UCRT64
MSYS2 automatically translates Unix-style paths (like /c/path/to/file) 
into Windows paths (C:\path\to\file) when passing arguments to native tools.

(This WAS a good idea in appveyor.yml that I abandoned.)
How to Create a Symlink in UCRT64
```
ln -s /ucrt64/bin/some-target my-link
```
Download PG source to  ./PGSOURCE

ln is ln [OPTION]... [-T] TARGET LINK_NAME.
```
-s: Creates a symbolic link instead of a hard link. 
-f: Forces the removal of existing destination files to allow the link to be created. 
-i: Prompts for confirmation before overwriting an existing destination. 
-r: Creates symbolic links relative to the link's location. 
-v: Verbose mode, printing the names of linked files. 
-T: Treats the LINK_NAME as a normal file always, rather than a directory
```

How to Remove Symlinks Safely Linux / macOS

Run 
```
rm link_name (for files or directories) or 
unlink link_name
```
```
ln -s . ${PLR_SOURCE} # ${PG_SOURCE}/contrib/plr
```