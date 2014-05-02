# Wheels
Wheels are the new standard for distribution of Python solutions (a common name for Python modules, -libraries or -applications)

If your SPK uses Python solutions, instead of using pybundles or compiling the solution into the Python SPK, you can use the 'wheel' format to distribute the solutions together with your SPK.

## Pure-python or cross-compiled wheels
- Some Python solutions do not contain C-extensions. Creating a wheel results in a pure-python wheel, which are platform independent. spksrc can create pure-python wheels while building the SPK.
- When Python solutions contain C-extensions, these will need to be cross-compiled. spksrc creates these wheels by using the Python SPK to cross-compile. The solution must be defined as a cross dependency in the Python SPK for the cross-compilation _and_ added as a cross dependency in the target SPK for distribution with your SPK.

Note: Some python solutions contain optional C-extensions (example: sqlalchemy). When using cross-compilation, the solution will perform better than the pure-python wheel, but both will work.

# How does spksrc handle wheels?
When `WHEELS` is defined in a Makefile, spksrc executes a set of tasks specific to wheels:
- First, the solutions defined in `WHEELS` are stored in a requirements.txt in `/$(WORK_DIR)/wheelhouse`.
- Next, `spksrc/distrib/wheelhouse/$(ARCH)` is searched to see if a suitable cross-compiled wheel is available. If one is available, the wheel will be copied to the packages `/$(WORK_DIR)/wheelhouse` directory.
- If a cross-compiled wheel cannot be found, an attempt will be made to build a pure-python wheel. This will be done in `/$(WORK_DIR)/wheelbuild`.
- When the pure-python wheel is built successfully, it will be copied from `/$(WORK_DIR)/wheelbuild` to `/$(WORK_DIR)/wheelhouse`.

spksrc will then resume its normal activities to build the SPK.

# Example
Let's look at creating a Mercurial SPK for the 88f6281 architecture.

## Define wheels
To start off, in `spksrc/spk/mercurial/Makefile`, `WHEELS = mercurial==2.8.2` is defined.

## Cross-compiling wheels
As mentioned above, there are two types of wheels. In this case, a cross-compiled mercurial wheel is needed, as the mercurial solution contains C-extensions.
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
`${INSTALL_DIR}/env/bin/pip install --no-deps --no-index -I -f ${INSTALL_DIR}/share/wheelhouse -r ${INSTALL_DIR}/share/wheelhouse/requirements.txt > /dev/null`
- Execute `make arch-88f6281`

You should end up with a mercurial SPK in `spksrc/packages/`.

# Tips and tricks
- It is recommended to provide specific versions. Example: `mercurial==2.8.2`
- Use quotes if the versions you specify contain `<` or `>`. Example: `WHEELS = "whoosh>=2.4.0,<2.5.0" "celery>=2.2.5,<2.3.0" babel==0.9.6`
- You can provide a requirements.txt with the necessary solutions. Define `WHEELS = src/requirements.txt` in the Makefile. It will be copied to `/$(WORK_DIR)/wheelhouse` when spksrc is processing WHEELS.
- Currently, it is not possible for an SPK to depend on another SPK. When using cross-compiled wheels, you must manually create the Python SPK _before_ creating your SPK.
- When a cross-compiled wheel cannot be found, and building a pure-python wheel fails, the build process will halt with an error. See below for details.
- In some cases, wheels appear to build successfully as a pure-python wheel, but fail to install or work correctly on the target (example: PyYAML). Try to cross-compile the wheel and try again.

## Error when building an SPK with `WHEELS` defined
By default, spksrc attempts to build a pure-python wheel if a cross-compiled wheel cannot be found. 
Several types of errors may occur, e.g. a mention of missing Python headers or `'gcc' failed with exit status 1` etc. See below for an example.
This is an indication the wheel should be cross-compiled.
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

## Generc issues when building wheels
As Wheel is a young format, you might run into issues when building wheels: not all solutions have been made compatible with the format yet, and cross-compilation adds another layer of difficulty.
Try to compile the solution as a normal python module (using `include ../../mk/spksrc.python-module.mk`), solve the issues you encounter, and then retry building the wheel (using `include ../../mk/spksrc.python-wheel.mk`). 