It s possible to use the GNU debugger for debugging the OpenModelica compiler itself, the generated code and the C/C++ runtimes.

## Debug OMC

For the MetaModelica files C code is generated and has `#line` directives to link back to the original code.

### Troubleshooting

#### Ignore `SIGPWR` and `SIGXCPU`

The garbage collector is using these signals to communicate between threads.
You can ignore them directly in gdb by typing

```
(gdb) handle SIGPWR nostop noprint
(gdb) handle SIGXCPU nostop noprint
```

For VSCode you can add it to your launch.json

```json
"setupCommands": [
    {
      "description": "Handle SIGPWR",
      "text": "handle SIGPWR nostop noprint",
      "ignoreFailures": true
    },
    {
      "description": "Handle SIGXCPU ",
      "text": "handle SIGXCPU nostop noprint",
      "ignoreFailures": true
    }
]
```

### Example

M.mo
```modelica
model M
  Real x(start=1, fixes=true);
equation
  der(x) = x;
end M;
```

test.mos
```Modelica
loadFile("M.mo"); getErrorString();
buildModel(M); getErrorString();
```

Start debugging
```bash
gdb omc
r test.mos
```

----------------------------------------

## Debug C/C++ runtime and generated model code

### Troubleshooting

#### Step into the generated code

For a model `M` there is `M.makefile` generated.
In there you need to change `OMC_CFLAGS_OPTIMIZATION`

```makefile
OMC_CFLAGS_OPTIMIZATION=-O0 -g
````

Remove all `*.o` files and the executable `M` and re-build the simulation executable by running

```bash
$ make -f M.makefile -j4
```

### Example

M.mo
```modelica
model M
  Real x(start=1, fixes=true);
equation
  der(x) = x;
end M;
```

Build model `M` with omc:

test.mos
```
loadFile("M.mo"); getErrorString();
buildModel(M); getErrorString();
```

Debug with gdb. Don't forget to pass [simulation flags](https://openmodelica.org/doc/OpenModelicaUsersGuide/latest/simulationflags.html) to the executable, for example:

```bash
$ gdb M
(gdb) r -s=dassl -lv=LOG_SOLVER
```
