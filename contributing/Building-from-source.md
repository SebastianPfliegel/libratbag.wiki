If your distributor doesn't provide *libratbag* or you want to stay bleeding edge you may want to build the program from source. You can either use the git `master` branch to have the latest updates or you can use the official releases by downloading the [latest release](https://github.com/libratbag/libratbag/releases). The following example assumes you want to use the `master` branch.

## Dependencies

The *libratbag* project uses the [meson build system](http://mesonbuild.com) which in turn uses [ninja](https://ninja-build.org) to invoke the compiler. Beside these two build systems *libratbag* relies on additional dependencies. Following commands will install the necessary dependencies on a current Ubuntu system:

    > sudo apt-get update
    > sudo apt-get install -y tree git gcc g++ pkg-config check libudev-dev libevdev-dev libsystemd-dev valgrind python3-gi python3-evdev libglib2.0-dev python3-lxml python3-dev swig python3-pip systemd ninja-build
    > sudo pip3 install --upgrade pip
    > sudo pip3 install meson

## Compiling

Run the following commands to clone *libratbag* and initialize the build:

    > git clone https://github.com/libratbag/libratbag.git
    > cd libratbag
    > meson build --prefix=/usr/

And to build or re-build after code-changes, run:

    > ninja -C build
    > sudo ninja -C build install

## What if the build fails

Building on your system may fail due to the causes below:

* **UnicodeDecodeError: 'ascii' codec can't decode byte 0xe2 in position 7317: ordinal not in range(128)**

    Your system's locale is **not** set to a UTF-8 codepage. Before running `meson` change the locale temporarily by exporting `LANG`:

        > export LANG=en_US.utf8

* **Error during basic setup: [Errno 2] No such file or directory: '/libratbag/build'**

    You're using an old *meson* version which does not create the `build` directory if it doesn't exist. Just create the directory yourself.

* **Unknown function "add_project_arguments"**

    Again, you're using an old version of *meson*. If you installed *meson* using your distribution's repository you might want to consider installing/upgrading *meson* by using Python's very own *pip*:

        > sudo pip3 install --upgrade pip
        > sudo pip3 install meson

If your problem is not listed, don't worry! Just create a [new issue](https://github.com/libratbag/libratbag/issues) and the *libratbag* team will try to help you.