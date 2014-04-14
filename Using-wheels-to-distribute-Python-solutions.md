# Wheels
Wheels are the new standard for distribution of Python solutions.

If your SPK uses python solutions (common name for Python modules, -libraries or -applications): instead of using pybundles or compiling the solution into the Python SPK, you can use the 'wheel' format to distribute the solutions together with your SPK.

## Pure-python or cross-compiled wheels
- Pure-python wheels are usually platform independent, and do not contain C-extensions. spksrc creates these wheels while building the SPK.
- Cross-compiled wheels contain C-extensions to speed up the solution once it's installed. spksrc creates these wheels by using the Python SPK to cross-compile.

# How does spksrc handle wheels?
When `WHEELS` is defined in a Makefile, spksrc executes a set of tasks specific to wheels:
- First, the solutions defined in `WHEELS` are stored in a requirements.txt in `/$(WORK_DIR)/wheelhouse`.
- Next, `spksrc/distrib/wheelhouse/$(ARCH)` is searched to see if a suitable cross-compiled wheel is available. If one is available, the wheel will be copied to the packages `/$(WORK_DIR)/wheelhouse` folder.
- If a cross-compiled wheel cannot be found, an attempt will be made to build a pure-python wheel. This will be done in `/$(WORK_DIR)/wheelbuild`.
- When building the pure-python wheel is completed succesfully, it will be copied from `/$(WORK_DIR)/wheelbuild` to `/$(WORK_DIR)/wheelhouse`.
spksrc will then resume its normal activities to build the SPK.

# Example
Let's look at creating a Mercurial SPK for the 88f6281 architecture.

## Define wheels
To start off, in `spksrc/spk/mercurial/Makefile`, `WHEELS = mercurial==2.8.2` is defined.

## Cross-compiling wheels
As mentioned above, there are two types of wheels. In this case, a cross-compiled mercurial wheel is used, to speed it up as much as possible. 
So, before building the SPK, a cross-compiled wheel needs to be built. The method used is similar to normal Python dependencies:
- Ensure `spksrc/cross/mercurial` is available
- In `spksrc/cross/mercurial/Makefile`, add in the needed dependencies to build the wheel. In this case `DEPENDS = cross/docutils`
- In `spksrc/cross/mercurial/Makefile`, define `include ../../mk/spksrc.python-wheel.mk`, to ensure a cross-compiled wheel is created.
- In `spksrc/spk/python/Makefile`, add `cross/mercurial` to `DEPENDS`
- Compile Python with `make arch-88f6281`

The result is that `spksrc/distrib/wheelhouse/88f6281` contains a new wheel: `mercurial-2.8.2-cp27-none-any.whl`. 

## Build the SPK
After compiling the wheel, we can go back to the Mercurial SPK.
- In spksrc/spk/mercurial/src/installer, include a generic command to install all available wheels into a python virtual environment:
`${INSTALL_DIR}/env/bin/pip install --use-wheel --no-deps --no-index -U --force-reinstall -f ${INSTALL_DIR}/share/wheelhouse -r ${INSTALL_DIR}/share/wheelhouse/requirements.txt > /dev/null 2>&1`
- Execute `make arch-88f6281`

You should end up with a mercurial SPK in `spksrc/packages/`

# Tips and tricks
- It is recommended to provide specific versions. Example: `mercurial==2.8.2`
- Use quotes if the versions you specify contain `<` or `>`. Example: `WHEELS = "whoosh>=2.4.0,<2.5.0" "celery>=2.2.5,<2.3.0" babel==0.9.6`
- You can provide a requirements.txt with the necessary solutions. Define `WHEELS = src/requirements.txt` in the Makefile. It will be copied to `/$(WORK_DIR)/wheelhouse` when spksrc is processing WHEELS.

## Error when building an SPK with `WHEELS` defined
By default, spksrc attempts to build a pure-python wheel if a cross-compiled wheel cannot be found. 
If the following error occurs while building the wheel, this is an indication to cross-compile the solution with Python:
```
./python/umemcache.cpp:32:20: fatal error: Python.h: No such file or directory
compilation terminated.
error: command 'gcc' failed with exit status 1
[..]
----------------------------------------
  Failed building wheel for umemcache
[..]
Failed to build umemcache
```

## Error when cross-compiling wheels
As Wheel is a young format, you might run into issues when building wheels: not all solutions have been made compatible with the format yet, and cross-compilation adds another layer of difficulty.
Try to compile the solution as a normal python module, solve the issues you encounter, and then retry building the wheel.