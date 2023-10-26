# Memcheck with Valgrind

To search for memory management issues [Valgrind](https://valgrind.org/) can be used.

## Usage

```bash
valgrind --suppressions=omc-boehm-gc.suppr --leak-check=full -v ./my-application
```

### Boehm GC suppressions

The [Boehm–Demers–Weiser garbage collector](https://www.hboehm.info/gc/) will trigger a lot of warnings.
To suppress them a suppression file was generated using

```bash
valgrind --gen-suppressions=all --leak-check=full -v ./my-application
```

A simplified version is  just:
omc-boehm-gc.suppr
```
{
   boehm
   Memcheck:Cond
   ...
   fun:GC_*
}
```

## Troubleshooting

  - Clang 14 and Valgrind results in error messages like `### unhandled dwarf2 abbrev`.
    Update Valgrind or change to another C compiler, e.g. GCC. See https://bugs.kde.org/show_bug.cgi?id=452758