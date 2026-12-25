Adding a `group` optional key to each function in the file list. By default, each function derives its group from the object name, e.g.
```yaml
src/Foo/Bar/barBiz.o:
  '.text':
    - offset: 0x12345678 # this function has group = "src/Foo/Bar/barBiz"
                         # everything after the first . in the file name is omitted in the group name
      size: 124
      label: asdf
```
However, for functions defined in header, they are put into the first TU that references them, which might not be the actual "group" we want for tracking decomp progress, in this case the group can be overriden:
```yaml
src/Foo/Bar/barBiz.o:
  '.text':
    - offset: 0x12345678  # this function now has group = "src/Foo/Bar/barActual"
      group: src/Foo/Bar/barActual                   
       size: 124
      label: asdf
      lazy: true # likely to be lazy
```
the progress tool will simply use this information to display grouped progress. The existing `-g/--group-by [GROUP_TYPE]` flag will be changed to `-g/--group GROUPS` to filter by certain groups. To display progress by groups, there will be a new flag `--depth GROUP_DEPTH` (default 0 without -g or 1 with -g). For example if the groups are:
```
lib/Abc
lib/Xyz
src/Foo/Bar
src/Foo/Biz
```
Then `depth=1` displays groups `lib` and `src/Foo` (because only 1 child group exists, it's flattened),
and `depth=1` displays all 4

The output will be one section per group (imagine the numbers add up to 100)
```
lib:
            matching:  32563  (28.69%)    3.93 MB
non-matching (major):   2180   (1.92%)  248.26 KB
non-matching (minor):    173   (0.15%)  116.91 KB
      not decompiled:  57355  (50.54%)   14.62 MB
                 WIP:   7588   (6.69%)    1.71 MB
    library function:  13632  (12.01%)    4.55 MB
src/Foo:
            matching:  32563  (28.69%)    3.93 MB
non-matching (major):   2180   (1.92%)  248.26 KB
non-matching (minor):    173   (0.15%)  116.91 KB
      not decompiled:  57355  (50.54%)   14.62 MB
                 WIP:   7588   (6.69%)    1.71 MB
    library function:  13632  (12.01%)    4.55 MB
(overall):
            matching:  32563  (28.69%)    3.93 MB
non-matching (major):   2180   (1.92%)  248.26 KB
non-matching (minor):    173   (0.15%)  116.91 KB
      not decompiled:  57355  (50.54%)   14.62 MB
                 WIP:   7588   (6.69%)    1.71 MB
    library function:  13632  (12.01%)    4.55 MB

     total functions: 113491             25.17 MB
```

