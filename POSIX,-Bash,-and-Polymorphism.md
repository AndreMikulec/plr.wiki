## literalMembership: `nominal` xor `ordinal` (sometimes `known in advance` vs 'not-known in advance`)

HINT `literalMembership is an Array` (SEE BASH CODE BELOW)
```
declare -A literalMembership
literalMembership=([versionRequested]=nominal [MATRIXVARIABLE]=nominal/ordinal)
```

```
matrix item
Rversion: Rpatched

RversionRequestedbyUser: Rpatched
RversionRequestedbyUserliteralMembership: nominal

RversionRequestedbyUser: 4.6.1
RversionRequestedbyUserliteralMembership: ordinal
```

versionClassMembership: Version
versionClass: nominal

### nominal vs ordinal

Overview
```
Nominal data names categories without any order, 
while ordinal data places categories in a meaningful rank or sequence.
```
nominal: `Rpatched Rdevel repo`
ordinal: `18 19 20 4.6.0 4.6.1`

## buildProfile: `nominals`

`if-then-logic` stored `HIGH (preferred) in the yaml` vs `lower in the POSIX bash .sh files` 

buildProfileMembership: Build
buildProfile: CygwinBuild
```
if [ "${buildProfile}" == "CygwinBuild" ]
then
  export PreServiceStartStop="true"
fi
```
AI query: `fake Polymorphism in non object oriented programming languages ?`
RE-GENERALIZE

```
Note: bash has `!Variable`
```

That is ...
1.  Function Pointers inside Structs (The "VTABLE" Simulation) ... `loop` 
2.  Tagged Unions and switch Blocks (Ad-hoc Matching) ... `switch\case`
3.  Untyped Generic Pointers (void*) (ANDRE - STILL CAN USE Bash !VARIABLE)
```
    The polymorphic function processes the data blindly, 
      relying on the caller to pass helper functions 
      that know how to unpack the underlying data.
    // qsort doesn't care what data type it is sorting. (ANDRE - STILL CAN USE Bash !VARIABLE)
    // It achieves polymorphism via an untyped pointer and a custom comparison function pointer.
    void qsort(void *base, size_t nitems, size_t size, int (*compar)(const void *, const void *));
```

Get the index of a value in a Bash array
(SAME on AnonymousUser@ANONYMOUSU UCRT64 )
```
AnonymousUser@ANONYMOUSU ~
$ declare -A myArray

AnonymousUser@ANONYMOUSU ~
$ myArray=([red]=0 [orange]=1 [green]=2)

HARD-CODED
AnonymousUser@ANONYMOUSU ~
$ echo ${myArray[green]}
2

NON-HARD-CODED (SOFT)
AnonymousUser@ANONYMOUSU ~
$ echo ${myArray['green']}
2
```
Get the index of a value in a Bash array
2013 SEEN 2026
https://stackoverflow.com/questions/15028567/get-the-index-of-a-value-in-a-bash-array


AI query: `fake Polymorphism in non object oriented programming languages ?`
DETAIL

1. Function Pointers inside Structs (The "VTABLE" Simulation)
```
This is the closest approximation to true OOP runtime polymorphism and is 
heavily used in systems programming (e.g., the Linux Kernel, hardware 
drivers).

Instead of an object inheriting from a base class, a standard procedural data structure (struct) explicitly holds pointers to functions. Different 
instances of the structure are initialized with different functions, altering their behavior at runtime.
```
C
```
#include <stdio.h>

// 1. Define the interface structure holding function pointers
typedef struct Animal {
    const char* name;
    void (*makeSound)(); // Function pointer mimicking a virtual method
} Animal;

// 2. Define concrete functions
void dogSound() { printf("Woof!\n"); }
void catSound() { printf("Meow!\n"); }

int main() {
    // 3. Instantiate structures with different function assignments
    Animal dog = {"Buddy", dogSound};
    Animal cat = {"Whiskers", catSound};

    // 4. Polymorphic execution
    Animal* polymorphic_array[] = { &dog, &cat };
    for(int i = 0; i < 2; i++) {
        polymorphic_array[i]->makeSound(); // One call, different behaviors!
    }
    return 0;
}
```

2. Tagged Unions and switch Blocks (Ad-hoc Matching)
```
union paired with a type discriminator "tag" (an enum). A single wrapper 
function then routes the execution logic using conditional statements based 
on the tag.
```
```
Note: While OOP developers often criticize this as an anti-pattern that violates the Open/Closed Principle, it is highly performant and forms the conceptual foundation for Pattern Matching in modern languages like Rust and Zig
```
C
```
typedef enum { SHAPE_CIRCLE, SHAPE_SQUARE } ShapeType;

typedef struct {
    ShapeType type;
    union {
        float radius;
        float side;
    } data;
} Shape;

// A single function that behaves differently based on the underlying variant type
float calculateArea(Shape* s) {
    switch(s->type) {
        case SHAPE_CIRCLE: return 3.1415f * s->data.radius * s->data.radius;
        case SHAPE_SQUARE: return s->data.side * s->data.side;
        default: return 0.0f;
    }
}
```
3. Untyped Generic Pointers (void*)
```
Before languages introduced generic constraints, procedural languages 
achieved polymorphism by completely stripping away type information using 
raw memory addresses (void* in C).
```
```
The polymorphic function processes the data blindly, relying on the caller 
to pass helper functions that know how to unpack the underlying data. A 
classic example of this is C's standard library sorting tool, qsort.
```
C
```
// qsort doesn't care what data type it is sorting. 
// It achieves polymorphism via an untyped pointer and a custom comparison function pointer.
void qsort(void *base, size_t nitems, size_t size, int (*compar)(const void *, const void *));
```