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

## Error when building an SPK containing wheels
If spksrc cannot find a suitable wheel and the solution fails to build during SPK building, an exception will occur. Unfortunately, pip does not handle the error gracefully. It looks like this:
```
===>  Processing wheels of mercurial
===>  Creating requirements file
===>  Building and moving wheels to package wheelhouse
Downloading/unpacking mercurial==2.8.2 (from -r /spksrc/spk/mercurial/work-88f6281/wheelhouse/requirements.txt (line 1))
Cleaning up...
Exception:
Traceback (most recent call last):
[..]
MissingSchema: Invalid URL u'/spksrc/spk/mercurial/../../distrib/wheelhouse/88f6281/': No schema supplied. Perhaps you meant http:///spksrc/spk/mercurial/../../distrib/wheelhouse/88f6281/?
Storing debug log for failure in /.pip/pip.log
make[1]: *** [wheel_target] Error 2
make[1]: Leaving directory `/spksrc/spk/mercurial'
make: [arch-88f6281] Error 2 (ignored)
```
This exception usually means the solution should be cross-compiled.

# Drawbacks
As Wheel is a young format, you might run into issues when building wheels. If cross-compiling the wheel does not solve the issue, the code might need to be patched. Preferably by the owner, or via applying a patch in spksrc.