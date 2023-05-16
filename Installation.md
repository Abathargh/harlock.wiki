- [Download a binary](#download-a-binary)
- [Install without cloning](#install-without-cloning)
- [Build from source](#build-from-source)

## Download a binary

You can download the latest pre-built binary for your architecture/os from 
the [harlock release page](https://github.com/Abathargh/harlock/releases).


## Install without cloning

**Required: Go 1.18+**

If you have installed the go toolchain, you can directly install the interpeter using the following command:


```bash
go install github.com/Abathargh/harlock/cmd/harlock@latest
```

Changing the `latest` bit with the version you desire to download, if you do not want the latest committed version.

For example, if you wanted to install version v0.4.1, you would use the following command:

```bash
go install github.com/Abathargh/harlock/cmd/harlock@v0.4.1
```

## Build from source

Builds are executed using the linker flags to strip the debug symbols 
from the binaries, to achieve smaller sized executables.

```bash
make build    # build in place
make install  # build and install in $GOPATH/bin
```
