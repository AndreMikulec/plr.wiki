meson_options.txt Only input to meson.build
```
(exact abolute path-file)
PG_CONFIG_EXE
R_RSCRIPT_EXE
```

Custom meson.build installer/zipper/archiver/releaser
1. See PG/meson.build
2. See Python `bindist` installer in https://github.com/orafce/orafce/blob/aec025fafa7862c08722239e614b9bbd959a45c9/meson.build
(okbob - Pavel Stehule - PostgreSQL developer )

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
