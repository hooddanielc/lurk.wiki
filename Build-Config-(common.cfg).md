A ".cfg" file tells the project how to build a target. The syntax of config is python with a lot of stuff taken out except for expressions. Below is an example of a config file. `common.cfg` is the default config file. You can specify config fly by passing `--cfg anyconfig` parameter.

```python
# cc is used in the compile step for a .cc file
cc = Obj(
  tool=os.environ['empp'],
  flags=[ '--std=c++14', '-Wno-warn-absolute-paths' ],
  hdrs_flags=[ '-MM' ]
)

# link is used in the link step for output of compile step
link = Obj(
  tool=os.environ['empp'],
  flags=[ '-pthread' ]
)

# make tool to execute against generated make file
make = Obj(
  tool=os.environ['emmake'],
  flags=[ 'make' ],
  force_flag='-B',
  all_pseudo_target='all'
)
```