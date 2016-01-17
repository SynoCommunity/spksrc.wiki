# As an example, let's start with building the Transmission package from start to finish:

    git clone https://github.com/SynoCommunity/spksrc.git
    cd spksrc/
    make setup
    cd spk/transmission
    make arch-88f6281

# What have I done?

* You cloned the repository
* Created a settings file with ``make setup``
* Went into the directory of the SPK for transmission
* Started building the SPK for the architecture 88f6281

  * To list all available architectures use ``ls toolchains`` from within the ``spksrc`` directory. Remove the prefix syno- to have the actual architecture.
  * An overview of which architecture is used per Synology model can be found on the wiki page [Architecture per Synology model](https://github.com/SynoCommunity/spksrc/wiki/Architecture-per-Synology-model).

At the end of the process, the SPK will be available in ``spksrc/packages/``

# What is spksrc doing?

* First spksrc will read ``spksrc/spk/transmission/Makefile``
* Download the adequate toolchain for the chosen architecture
* Recursively:

  * Process dependencies if any
  * Download the source in ``spksrc/distrib/``
  * Extract the source
  * ``configure``
  * ``make``
  * ``make install``

* Package all the requirements into a SPK under ``spksrc/packages/``:

  * Binaries
  * Installer script
  * Start/Stop/Status script
  * Package icon
  * Wizards (optional)
  * Help files (optional)

Contribute
----------
Creating an SPK usually starts with cross-compiling the underlying package(s). To do so, you can copy an existing Makefile from another package. For example:

* Copy a standard cross package like ``spksrc/cross/transmission/Makefile``
  in your new package directory ``spksrc/cross/newpackage/``
* Edit the Makefile variables so it fits your new package
* Empty variables ``DEPENDS`` and ``CONFIGURE_ARGS`` in the Makefile
* Try to cross-compile and fix issues as they come (missing dependencies, configure arguments, patches)

  * ``cd spksrc/cross/newpackage/``
  * ``make arch-88f6281``
  * Use ``make clean`` to clean up the whole working directory after a failed attempt
  
* Once you have been able to successfully cross-compile a package, create a PLIST file with the same syntax as
  ``spksrc/cross/transmission/PLIST`` but based on the auto-generated PLIST for your
  new package at ``spksrc/cross/newpackage/work-88f6281/newpackage.plist``
For more background, see [PLIST files](https://github.com/SynoCommunity/spksrc/wiki/PLIST-files).

The next step is to create the SPK itself:

* Copy a standard SPK directory like ``spksrc/spk/transmission``
  in your new SPK directory ``spksrc/spk/newspk``
* Edit the Makefile so it fits the new SPK
* Build and test to make sure it works

After all that hard work, submit a pull request to have your work merged with the main repository
on GitHub and published in [SynoCommunity's repository](https://synocommunity.com)

If you are not familiar with git or GitHub, please refer to the excellent [GitHub help pages](https://help.github.com).