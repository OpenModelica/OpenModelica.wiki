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