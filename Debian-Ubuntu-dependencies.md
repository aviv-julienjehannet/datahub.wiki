# Environment

```
WSL version: 2.2.4.0
Kernel version: 5.15.153.1-2
WSLg version: 1.0.61
MSRDC version: 1.2.5326
Direct3D version: 1.611.1-81528511
DXCore version: 10.0.26091.1-240325-1447.ge-release
Windows version: 10.0.22631.3880
```

# Requirements

- [Installing gh on Linux and BSD](https://github.com/cli/cli/blob/trunk/docs/install_linux.md)

# Debian/Ubuntu dependencies

```shell
sudo apt install python3-dev python3-venv
sudo apt install python3-setuptools python3-pip
sudo apt install python3.10-venv libkrb5-dev libsasl2-dev python-dev-is-python3 libldap2-dev libssl-dev

./gradlew
cd metadata-ingestion
../gradlew :metadata-ingestion:installDev
```