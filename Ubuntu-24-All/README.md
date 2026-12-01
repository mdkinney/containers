# Ubuntu 24 All Images

The 'dev' image of this set is suitable for development and uses a non-standard entry-point
script which changes the user inside the container to match the outside user
and expects the users home directory to be shared.
It can be run like this:
```
docker run -it \
       -v "${HOME}":"${HOME}" -e EDK2_DOCKER_USER_HOME="${HOME}" \
       ghcr.io/tianocore/containers/ubuntu-24-all-dev:latest /bin/bash
```

To enter the container as 'root', prepend the command to run with `su`, for example
```
docker run -it \
       -v "${HOME}":"${HOME}" -e EDK2_DOCKER_USER_HOME="${HOME}" \
       ghcr.io/tianocore/containers/ubuntu-24-all-dev:latest su /bin/bash
```

The images provide the ["edkrepo" tool](https://github.com/tianocore/edk2-edkrepo).

## GCC versions

The images include GCC 13 and 14 for the native, x32, AArch64, RISC-V, and
LoongArch targets. GCC 15 is available for the native target, including 32-bit
and x32 builds using `-m32` and `-mx32`. GCC 15 comes from the
[Ubuntu Toolchain test PPA](https://launchpad.net/~ubuntu-toolchain-r/+archive/ubuntu/test);
its cross-compiler packages for the other targets are not available for Ubuntu
24.04. GCC 13 is the default for all targets.

Select the native compiler and its associated tools for the container with:

```sh
sudo update-alternatives --config gcc
gcc --version
```

Cross-compilers are selected independently. For example, to select GCC 14 for
AArch64:

```sh
sudo update-alternatives --set aarch64-linux-gnu-gcc /usr/bin/aarch64-linux-gnu-gcc-14
```

The other alternatives groups are `x86_64-linux-gnux32-gcc`,
`riscv64-linux-gnu-gcc`, and `loongarch64-linux-gnu-gcc`. Select GCC 13 or 14
separately for each target. Versioned executables such as `gcc-15` and
`aarch64-linux-gnu-gcc-14` can also be used directly. The image's
`GCC_MAJOR_VERSION` environment variable records the initial default and does
not change when alternatives are switched.

## Clang versions

The images include Clang and LLVM 20, 22, and 23. Version 20 comes from
Ubuntu's repositories; versions 22 and 23 come from
[apt.llvm.org](https://apt.llvm.org/). Clang 22 is the default.

Use versioned commands such as `clang-20` and `clang-23`, or select a complete
toolchain for the current shell by putting its directory first in `PATH`:

```sh
export PATH=/usr/lib/llvm-23/bin:$PATH
clang --version
```

Replace `23` with `20` or `22` to select a different version.

## Python versions

The images include Python 3.12, 3.13, 3.14, and 3.15. Python 3.12 is the
default for `python` and `python3`. The newer versions come from the
[deadsnakes PPA](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa), which
does not guarantee timely security updates.

To select a version for the current shell, create and activate a virtual
environment with its versioned executable. For example:

```sh
python3.15 -m venv ~/venvs/edk2-py315
. ~/venvs/edk2-py315/bin/activate
python --version
python -m pip --version
```

Use `deactivate` to return to the default, or activate a different virtual
environment to switch versions. Each environment has its own installed packages;
install them with `python -m pip`. Versioned executables such as `python3.13`
can also be invoked directly. Leave Ubuntu's system `python3` unchanged, since
system tools depend on Python 3.12.

