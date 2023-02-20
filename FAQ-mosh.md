# SynoCommunity Mosh package specific FAQ

[Mosh](https://mosh.org): the mobile shell

Because of package commands installation location, it is requirement to
explicitly provide `mosh-server` full path:

```
mosh --server=/usr/local/bin/mosh-server user@remotesystem
```

# Troubleshooting

Connecting from macOS client results in error: `The locale requested by LC_CTYPE=UTF-8 isn't available here.`
From [Fixing mosh failing on MacOS](http://pesin.space/posts/2020-10-05-mosh-macos/), the solution would be to add the following line to your `.profile` (or `.zprofile`) and restart the shell:
```
export LANG=en_US.UTF-8 LC_CTYPE=en_US.UTF-8
```