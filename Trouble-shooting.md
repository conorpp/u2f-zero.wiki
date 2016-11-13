If you have any problems please [open an issue](https://github.com/conorpp/u2f-zero/issues/new).

### Device not showing up under debugger/programmer.

If device is not showing up, try right clicking on debugger under devices and "Device configuration..." then select target part "EFM8UB11F16G-C-QSOP24".

### [Issue installing Simplicity Studio on Ubuntu 16.04](https://github.com/conorpp/u2f-zero/issues/35)

Simplicity Studio could try to install conflicting packages due to a known [16.04 bug](https://bugs.launchpad.net/ubuntu/+source/zlib/+bug/1512992).

Work around:

```bash
sudo apt-get -o Dpkg::Options::="--force-overwrite" install zlib1g-dev:i386
```

