# Unit List Implementation

Compilation (specifically linking) is a lossy process. Function and variable names and 
information of how source code is organized is lost. Therefore, the decompilation project
must store a "mapping" of how the decompiled implementation maps to the original binary.

Unlike other decomp projects where there might be separate files tracking the split of units
and the symbol names, in viking, the information is stored in a single file,
typically named `units.yaml`. The syntax is YAML-compatible, but certain parts are stricter
to allow for faster, parallel parsing.

The data is in text format so VCS and scripts can easily track and access it. However,
the volume of the data is so big that editing it manually in a text editor may be uneffective.
A GUI-editor is planned for the future to compensate that.

The name "object", "translation unit" and "unit" are used somewhat interchangeably.

## Specification

At the top-level, the unit list is a mapping of object (translation unit) names
to information of the unit. Each unit stores symbol information about the `.text`, `.data`
and `.bss` section separately:

```yaml
# (comments in parentheses in the examples are annotation to explain
#  the format and not in the output)
lib/x/y/z.cpp: # (Path of the decompiled source code the produces the unit)
  text: # (the .text section of this unit, a mapping of hex address to symbol information.
        #  the addresses are offsets in the original ELF)
                # (these column labels are for readability)
                # (the second column is that match quality code)
                # (size is in decimal)
                #  SIZE     NAME
    0x0000abc8: [   124,O,  _ZNK4sead15RuntimeTypeInfo6DeriveIN4ksys3act8BaseProcEE9isDerivedEPKNS0_9InterfaceE ]
                # (name can be empty for unlabeled/undecompiled symbols)
    0x0000ac44: [   124,U,  '' ]
                # (name can be an array if multiple symbols map to the same function, deduped by
                # compiler; common for C1/C2 ctors and D1/D2 dtors)
    0x0000acc0: [   124,O, [_ZN5uking6action17AppearNumHeroSealC1ERKN4ksys3act2ai10ActionBase7InitArgE,
                            _ZN5uking6action17AppearNumHeroSealC2ERKN4ksys3act2ai10ActionBase7InitArgE ]]
                # (additional metadata may be added as a 4-th column)
                # (the name can also be a temporary, unmangled string)
    0x0000ad3c: [   124,U,  Something::something,
                            { guess: true, lazy: true, group: lib/a/b/c }]
                            # (guess: the name of the symbol is made up by the decomp project,
                            #  not present in the original binary; currently this is FYI-only
                            #  and not used by the toolchain itself)
                            # (lazy: the symbol is lazily-placed into this object, typically
                            #  this means the symbol is defined in the header, and this object
                            #  happens to be the first to reference this symbol. Typically
                            #  marked V or W in the output of llvm-nm)
                            # (group: used to track decompilation progress by group. if omitted,
                            #  the object name is used as the group. Similar to how lazy works,
                            #  some header-defined symbols may be placed in a TU that it doesn't
                            #  logically belong to for progress-tracking purposes)
  data: ... # (the .data section, same syntax as text)
  bss: ... # (the .bss section, same syntax as text)
```

## Formatting

The example above shows the formatting of the file, which looks something like this with all
comments removed. Note an empty section is denoted `{}`. Objects are also separated with an
empty line.

```yaml
lib/x/y/z.cpp:
  text:         #  SIZE     NAME
    0x0000abc8: [   124,O,  _ZNK4sead15RuntimeTypeInfo6DeriveIN4ksys3act8BaseProcEE9isDerivedEPKNS0_9InterfaceE ]
    0x0000ac44: [   124,U,  '' ]
    0x0000acc0: [   124,O, [_ZN5uking6action17AppearNumHeroSealC1ERKN4ksys3act2ai10ActionBase7InitArgE,
                            _ZN5uking6action17AppearNumHeroSealC2ERKN4ksys3act2ai10ActionBase7InitArgE ]]
    0x0000ad3c: [   124,U,  Something::something,
                            { guess: true, lazy: true, group: lib/a/b/c }]
  data: {}
  bss: {}

lib/x/y/z2.cpp:
  ...
```

The parser divides the YAML into objects by the `object/name.cpp:` lines,
then each of the object sections is parsed in parallel. Therefore, each object name must be
on its own line, followed by a `;`, followed by lines containing valid YAML that is an object
(mapping) containing `text`, `data` and `bss` keys. The content of those sections can be any
format as far as the parser is concerned.

## Sorting

The unit list is not required to be sorted. However, the editor will emit edited file with
sorted data:
- Objects are sorted by address of the text section.
- Symbols within each section are sorted by address.

In particular, note the object names don't have to be sorted. Typically, the order of objects
are determined by the order they appear in the linker command, which depends on the
configuration of the original project and toolchain.

## Validation

The unit list is validated when loaded and before saved, if validation fails, it is a hard
error:
- No symbol can overlap on a global scope.
- There cannot be any gap within text, data and bss section of each object. Gaps
  are allowed between objects.
- There cannot be any duplicated symbols within one object. Duplicates are allowed between
  objects, since a symbol may have internal linkage (i.e. private to the TU).

## `check: false` objects

When migrating from other formats that do not track TU splits or the order of TUs,
or for some other reason, the symbols in some address ranges do not map to how the source
code is organized, the object may specify `check: false`:

```yaml
name-does-not-matter-here:
  check: false
  text: ...
  data: ...
  bss: ...

lib/x/y/z2.cpp:
  ...
```

The "object" is still validated, but some checks are skipped when checking for match:
- The symbols in this "object" don't have to be defined in a particular source file
- This "object" is excluded when checking the link order of TUs against the original ELF.







