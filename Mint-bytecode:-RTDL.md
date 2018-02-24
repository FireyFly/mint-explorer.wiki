The Mint bytecode format varies between each title--the opcodes are intrinsically tied to the game/revision of the engine.  This page documents the bytecode as seen in RTDL, the oldest of the titles using Mint.

See also [the mint-explorer source](https://github.com/FireyFly/mint-explorer/blob/master/js/mint/disassembler.js#L71).

## Instruction set
|  op | pseudo-syntax                 | comments
| --- | ----------------------------- | ----------------------------------
|  01 | `mov         rz, true       ` |
|  02 | `mov         rz, false      ` |
|  03 | `ld          rz, v          ` | Load 32-bit word (int or float) from *sdata*
|  04 | `ld str      rz, v          ` | Load string from *sdata*
|  05 | `mov         rz, rx         ` |
|  06 | `mov         rz, <res>      ` | Store result of most recent function call
|  07 | `argset      [z] rx         ` | Set argument position z to rx
|  08
|  09 | `getstatic   rz, v          ` | Load from *xref'd* static field
|  0a | `getderef    rz, rx         ` | `rz = *rx`
|  0b | `sizeof      rz, class:v    ` | Load size of *xref'd* class
|  0c | `putderef    rz, rx         ` | `*rz = rx`
|  0d | `putstatic   v, rz          ` | Store to *xref'd* static field
|  0e | `addi        rz, rx, ry     ` |
|  0f | `subi        rz, rx, ry     ` |
|  10 | `muli??      rz, rx, ry     ` |
|  11 | `divi??      rz, rx, ry     ` |
|  12 | `modi??      rz, rx, ry     ` |
|  13 | `inci        rz             ` |
|  14 | `negi?       rz, rx         ` |
|  15
|  16 | `addf        rz, rx, ry     ` |
|  17 | `subf        rz, rx, ry     ` |
|  18 | `mulf        rz, rx, ry     ` |
|  19 | `divf        rz, rx, ry     ` |
|  1a
|  1b
|  1c | `negf        rz, rx         ` |
|  1d | `lt int      rz, rx, ry     ` | All comparisons write a boolean result to rz
|  1e | `ne? int     rz, rx, ry     ` |
|  1f | `eq int      rz, rx, ry     ` |
|  20
|  21 | `lt float    rz, rx, ry     ` |
|  22
|  23
|  24
|  25
|  26
|  27 | `eq bool     rz, rx, ry     ` |
|  28 | `ne? bool    rz, rx, ry     ` |
|  29
|  2a | `bitor       rz, rx, ry     ` | Bitwise OR, works on ints
|  2b
|  2c
|  2d | `not         rz, rx         ` | Negates a bool
|  2e                               | | *(Some kind of interaction with host?)*
|  2f
|  30 | `jmp         v              ` | `PC += v`
|  31 | `jmp if      v, rz          ` | `PC += v if rz`
|  32 | `jmp not     v, rz          ` | `PC += v if not rz`
|  33 | `decl        z, x           ` | Declares function with z local regs, of with x are "special" (see below)
|  34 | `ret                        ` | (if void function)
|  35 | `ret         rx             ` | (if non-void function--in practice always(?) r0)
|  36 | `call        v              ` | Calls *xref'd* method
|  37                               | | *(Some kind of interaction with host--typically called with 1, 30, 60, 180. Possibly "wait n frames")*
|  38 | `copy?       rz, rx, ry     ` | memcpy(rz, rx, ry) essentially (ry tyically found via sizeof)
|  39
|  3a | `new         rz, v          ` | Create object of *xref'd* class
|  3b
|  3c | `del?        rz, v          ` | Delete object of *xref'd* class
|  3d | `getfield&   rz, v          ` | Load reference to *xref'd* static field
|  3e | `mkarray     rz             ` | Takes number of elements to allocate, works "in-place"(?) (see below)
|  3f | `getindex&   rz, rx         ` | Load reference to array slot, works "in-place"(?)
|  40 | `arrlength   rz, rx         ` | Loads length of array
|  41 | `delarray    rz             ` | Deallocates array (same reg that got mkarray'd)
| ...

* **sdata**: each Mint file has a static data section, used for 32-bit words (int, float) and string constants.  All loads from sdata are specified as an offset (so, commonly multiples of 4).
* **xref**: each Mint file has an xref table, which is how one references different entities (classes, methods, fields) from the bytecode.  All references to xrefs are specified as an index into the table.
  * In RTDL, xref table entries are pointers to strings specifying the full/pretty name or type signature of the referenced entity. (Very handy!)
