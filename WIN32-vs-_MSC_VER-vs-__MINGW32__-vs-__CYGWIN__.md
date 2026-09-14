

Do not use #ifdef _WIN32 to distinguish
```
_MSC_VER (which identifies MSVC) 
_MSC_VER Defined automatically by the Microsoft compiler. Its value represents the compiler version.
versus 
__MINGW32__ or __MINGW64__ 
(which identify the MinGW-w64 toolchain used by MSYS2).
__MINGW32__ Defined by the MinGW-w64 compiler in MSYS2 for both 32-bit and 64-bit Windows targets.
__MINGW64__ Defined specifically when targeting 64-bit Windows in MSYS2.
```
```
#if defined(_MSC_VER)
    // Code specific to Microsoft Visual C++ (MSVC)
    #define ENVIRONMENT_NAME "Microsoft Visual C++"

#elif defined(__MSYS__) || defined(__MINGW32__) || defined(__MINGW64__)
    // Code specific to MSYS2 / MinGW environments
    #define ENVIRONMENT_NAME "MSYS2 (MinGW)"

#else
    // Other compilers (like standalone Clang or Linux GCC)
    #define ENVIRONMENT_NAME "Unknown Environment"
#endif
```


_WIN32 and _WIN64
Cygwin FAQ, the native compiler strips these out to maintain POSIX compliance. However, you can force the compiler to predefine them by using the -mwin32 command-line flag.
```
If your code uses Windows functions, 
and some of the functionality is 64 bit Windows-specific, use _WIN64, 
which is defined on 64 bit Cygwin, as soon as you include windows.h. 
This should only be used in the most desperate of occasions, 
though, and only if it's really about a difference in Windows API functionality!
```
```
#ifdef __CYGWIN__
# ifdef _WIN64
    /* Code specific for 64 bit Windows */
# else
    /* Code specific for 32 bit Windows */
# endif
#endif
```
https://www.cygwin.com/faq.html

`!defined(WIN64)`
```
is a preprocessor conditional check in C and C++ 
that evaluates to true when the macro WIN64 has not been set.
32-Bit Code: Developers use this check to run specific code blocks 
when compiling for 32-bit systems instead of 64-bit systems.
```

WIN64 vs. _WIN64 
```
Official Microsoft Macro:
The standard Microsoft Predefined Macros use an underscore and are named _WIN64
```

Does Microsoft Visual C++ 32 bit systems define WIN32, WIN64, UCRT, UCRT64, _WIN32, _WIN64, _UCRT, _UCRT64 ?
```
_WIN32 (and potentially WIN32, depending on your build settings) 

_WIN32 Yes 
Predefined by the compiler. 
It is defined as 1 for all 32-bit and 64-bit Windows compilation targets.

WIN32 ConditionallyDefined by the SDK / Build Environment. 
It is usually injected into your project's preprocessor settings automatically 
by the Visual Studio template wizards, 
  but it is not built directly into the compiler executable.

_WIN64 -  compiler when targeting a 64-bit system (x64, ARM64).
WIN64  -  It is used conventionally for 64-bit project templates.

Does Microsoft Visual C++ 64 bit systems define WIN32, WIN64, UCRT, UCRT64, _WIN32, _WIN64, _UCRT, _UCRT64 ?
_UCRT - Not defined by MSVC or the Universal CRT headers.
_UCRT64 - Not used by MSVC.
UCRT64 - Used specifically by the MSYS2 environment subsystem, not MSVC.

_WIN32 Yes 
Built-in compiler macro. 
Defined as 1 for both 32-bit and 64-bit Windows targets for backwards compatibility.

_WIN64 Yes 
Built-in compiler macro. Defined as 1 strictly for 64-bit compilation targets (x64, ARM64).

WIN32 Yes (Usually)
Not built into the compiler, 
but added to the command line (/DWIN32) by default Visual Studio project templates and Windows SDK headers.
```


Identifying macOS 
Specifically
Because __APPLE__ is also defined for iOS and other Apple operating systems, 
combine it with __MACH__ 
```
#if defined(__APPLE__) && defined(__MACH__)
    // Code specific to macOS
#endif
2026-09-04T01:08:00.4702350Z #define __APPLE__ 1
2026-09-04T01:08:00.4822420Z #define __MACH__ 1
```

My Linux Mint (Ubuntu)
```
anonymoususer@ANONYMOUST:~/Desktop$ gcc  -dM -E -xc /dev/null | sort
#define __gnu_linux__ 1
#define __unix__ 1
#define __linux__ 1
```


Check out the predefined symbols in detail by running, for example
```
       $ gcc  -dM -E -xc /dev/null >gcc.txt
       $ gcc -mwin32 -dM -E -xc /dev/null >gcc-mwin32.txt
```
6.39.
What preprocessor macros do I need to know about?
https://www.cygwin.com/faq.html


UCRT64 - gcc.txt
```
#define _WIN64 1
#define _WIN32 1
#define __MINGW32__ 1
#define __MINGW64__ 1
```

UCRT64 - gcc-mwin32.txt
```
#define _WIN64 1
#define _WIN32 1
#define __MINGW32__ 1
#define __MINGW64__ 1
```

Cygwin 64 - gcc.txt
```
#define unix 1
#define __CYGWIN__ 1
no - _ming
```

Cygwin 64 - gcc-mwin32.txt
```
#define __CYGWIN__ 1
#define _WIN32 1
#define unix 1
no - _ming
```


AnonymousUser@ANONYMOUSU ~
$ cat print_all_helper.c

```
#include <stdio.h> // Required for printf()

/* int R_SignalHandlers = 1; */

int something() {

   R_SignalHandlers = 0;
   printf("Printing from something();\n");
   return 0; // Signals that the program ran successfully
}
```

. . . TESTING . . .

AnonymousUser@ANONYMOUSU ~
$ cat print_all.c

```
#include <stdio.h> // Required for printf()

#define XSTR(x) STR(x)
#define STR(x) #x

int something();

extern int R_SignalHandlers;

/* int R_SignalHandlers = 1; */

int main() {

    // Printing a simple message
    printf("Hello, Andre!\n\n");

    // put this into executable code
    printf("%s %s\n", "WIN32: ", XSTR(WIN32));
    printf("\n");
    printf("%s %s\n", "WIN64: ", XSTR(WIN64));
    printf("\n");
    printf("%s %s\n", "_WIN64: ", XSTR(_WIN64));
    printf("\n");
    printf("%s %s\n", "_UCRT: ", XSTR(_UCRT));
    printf("\n");
    printf("%s %s\n", "_MSC_VER: ", XSTR(_MSC_VER));
    printf("\n");
    printf("%s %s\n", "__MINGW32__: ", XSTR(__MINGW32__));
    printf("\n");
    printf("%s %s\n", "__CYGWIN__: ", XSTR(__CYGWIN__));
    printf("\n");
    printf("%s %s\n", "__linux__: ", XSTR(__linux__));
    printf("\n");

    something();

    return 0; // Signals that the program ran successfully
}
```

AnonymousUser@ANONYMOUSU ~
```
$ gcc print_all.c print_all_helper.c -o print_all; chmod +x print_all; ./print_all
print_all_helper.c: In function ‘something’:
print_all_helper.c:8:4: error: ‘R_SignalHandlers’ undeclared (first use in this function)
    8 |    R_SignalHandlers = 0;
      |    ^~~~~~~~~~~~~~~~
print_all_helper.c:8:4: note: each undeclared identifier is reported only once for each function it appears in
chmod: cannot access 'print_all': No such file or directory
-bash: ./print_all: No such file or directory
```


WITH ERROR CODE REMOVED

```
AnonymousUser@ANONYMOUSU ~
$ gcc print_all.c print_all_helper.c -o print_all; chmod +x print_all; ./print_all
Hello, Andre!

WIN32:  WIN32

WIN64:  WIN64

_WIN64:  _WIN64

_UCRT:  _UCRT

_MSC_VER:  _MSC_VER

__MINGW32__:  __MINGW32__

__CYGWIN__:  1

__linux__:  __linux__

Printing from something();
```



