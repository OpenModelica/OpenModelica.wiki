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

{
   boehm
   Memcheck:Value8
   ...
   fun:GC_*
}
```

## Troubleshooting

  - Clang 14 and Valgrind results in error messages like `### unhandled dwarf2 abbrev`.
    Update Valgrind or change to another C compiler, e.g. GCC. See https://bugs.kde.org/show_bug.cgi?id=452758
  - Valgrind fails to resolve symbols for shared libraries of FMUs. This could have multiple reasons:

    ```log
    ==177164==    at 0x4846828: malloc (in /usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so)
    ==177164==    by 0x9EF5D1E: ???
    ==177164==    by 0x9EF5C22: ???
    ==177164==    by 0x9ECEA61: ???
    ==177164==    by 0x9EC9736: ???
    ==177164==    by 0x3370E0: fmi2_instantiate (OMSimulator/3rdParty/fmi4c/src/fmi4c.c:2574)
    ```

    - FMU dynamic libraries are missing debug information. Check with `file` that `debug_info` and `not stripped` show up:

      ```bash
      file FMU/binaries/linux64/myFMU.so: [...] with debug_info, not stripped
      ```
      
      Check that `.debug_info` section shows up in the binary:

      ```bash
      readelf --sections ../binaries/linux64/myFMU.so
      [26] .debug_aranges    PROGBITS         0000000000000000  000c9d22
           00000000000014d0  0000000000000000           0     0     1
      [27] .debug_info       PROGBITS         0000000000000000  000cb1f2
           00000000000b3d42  0000000000000000           0     0     1
      [28] .debug_abbrev     PROGBITS         0000000000000000  0017ef34
           000000000001029e  0000000000000000           0     0     1
      [29] .debug_line       PROGBITS         0000000000000000  0018f1d2
           000000000003161c  0000000000000000           0     0     1
      [30] .debug_str        PROGBITS         0000000000000000  001c07ee
           0000000000010726  0000000000000001  MS       0     0     1
      [31] .debug_addr       PROGBITS         0000000000000000  001d0f14
           0000000000001860  0000000000000000           0     0     1
      [32] .debug_line_str   PROGBITS         0000000000000000  001d2774
           0000000000006493  0000000000000001  MS       0     0     1
      [33] .debug_rnglists   PROGBITS         0000000000000000  001d8c07
           000000000000003e  0000000000000000           0     0     1
      [34] .debug_str_o[...] PROGBITS         0000000000000000  001d8c45
           00000000000046e0  0000000000000000           0     0     1
      ```

    - Remove `dlclose`. Valgrind won't be able to resolve symbols if the dynamic library is unloaded before the program exits.
      E.g. comment `dlcose` in [fmi4c/src/fmi4c.c](https://github.com/OpenModelica/OMSimulator-3rdParty/blob/4ee9733a8fa6de86ce6fc18d775de4efbd7aae9f/fmi4c/src/fmi4c.c#L4562-L4566).

      ```C
      if (fmu->dll) {
      #ifdef _WIN32
        //FreeLibrary(fmu->dll);
      #else
        // dlclose(fmu->dll);
      #endif
      }
      ```