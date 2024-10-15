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

Install Debian image

```
wsl --install -d Debian
```

# Requirements

- [Installing gh on Linux and BSD](https://github.com/cli/cli/blob/trunk/docs/install_linux.md)

```
(type -p wget >/dev/null || (sudo apt update && sudo apt-get install wget -y)) \
	&& sudo mkdir -p -m 755 /etc/apt/keyrings \
	&& wget -qO- https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
	&& sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
	&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
	&& sudo apt update \
	&& sudo apt install gh -y
```

- Authenticate against github.com

```
# On Windows
TOKEN=$(gh auth token)

# On WSL
export BROWSER='/mnt/c/Program\ Files/Mozilla\ Firefox/firefox.exe'
echo $TOKEN | gh auth login --with-token
```

# Debian/Ubuntu dependencies

```shell
sudo apt install python3-dev python3-venv
sudo apt install python3-setuptools python3-pip
sudo apt install libkrb5-dev libsasl2-dev python-dev-is-python3 libldap2-dev libssl-dev
sudo apt install openjdk-17-jdk
```

# Build
 
```
gh repo clone aviv-julienjehannet/datahub
cd datahub

./gradlew
cd metadata-ingestion
../gradlew :metadata-ingestion:installDev
```

# Testing

```
cd metadata-ingestion
source venv/bin/activate
datahub version  # should print "DataHub CLI version: unavailable (installed in develop mode)"

/etc/init.d/docker start

# Install, including all dev requirements.
pip install -e '.[dev]'

# For running integration tests, you can use
pip install -e '.[integration-tests]'

# Run the full testing suite
pytest -vv
```

# Publish

Bump devel version in `src/datahub/__init__.py`, then build package:

```
python -m build
```


# Resources

- https://datahubproject.io/docs/metadata-ingestion/developing/#testing
- https://datahubproject.io/docs/developers/