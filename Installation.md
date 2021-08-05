Speaking Eye can be installed in two different ways: [for developing](https://github.com/alena-bartosh/speaking-eye/wiki/installation#installation-from-sources) and [for regular using](https://github.com/alena-bartosh/speaking-eye/wiki/installation#installation-with-pip) (production).  
Anyway, you will need some system dependencies.

### System dependencies

```sh
sudo apt-get install \
    python3-dev \
    python3-venv \
    libcairo2-dev \
    libgirepository1.0-dev \
    python3-gi \
    gir1.2-gtk-3.0 \
    gir1.2-wnck-3.0 \
    gir1.2-appindicator3-0.1 \
    gir1.2-notify-0.7
```

### Installation with pip

```
pip install speaking-eye
```

_WIP_

### Installation from sources

[Quick installation guide (video)](https://github.com/alena-bartosh/speaking-eye/wiki/installation#quick-installation-guide-for-dev)

1. [Install requirements](https://github.com/alena-bartosh/speaking-eye/wiki/installation#setup)
2. [Set auto start](https://github.com/alena-bartosh/speaking-eye/wiki/installation#set-auto-start)
3. [Manually run at first time](https://github.com/alena-bartosh/speaking-eye/wiki/installation#one-time-start) or reboot the system

#### Setup
```sh
git clone https://github.com/alena-bartosh/speaking-eye.git && \
cd speaking-eye && \
make install
```

#### Usage
```sh
SE_ARGS=--help make start
```

```
usage: speaking_eye.py [-h] [--log-level] [-c]

[speaking-eye] Track & analyze your computer activity

optional arguments:
  -h, --help      show this help message and exit
  --log-level     debug/info/warning/error
  -c , --config   config path
```

#### One-time start
```sh
make start
```

#### Set auto start
Speaking Eye will automatically turn on after system startup
```sh
make install/systemd
```

#### Run type checking & linter & unittests
```sh
make checks
```

### Quick installation guide for dev

[![speaking-eye installation](https://img.youtube.com/vi/x2HaQlQTiTM/0.jpg)](https://youtu.be/x2HaQlQTiTM)