### Installation from sources

[Quick installation guide (video)](https://github.com/alena-bartosh/speaking-eye/wiki/installation-for-dev#quick-installation-guide-for-dev)

0. [Install system dependencies](https://github.com/alena-bartosh/speaking-eye/wiki/installation-for-dev#system-dependencies)
1. [Install requirements](https://github.com/alena-bartosh/speaking-eye/wiki/installation-for-dev#setup)
2. [Disable auto start in config](https://github.com/alena-bartosh/speaking-eye/wiki/installation-for-dev#change-config)
3. [Set systemd auto start](https://github.com/alena-bartosh/speaking-eye/wiki/installation-for-dev#set-auto-start)
4. [Manually run at first time](https://github.com/alena-bartosh/speaking-eye/wiki/installation-for-dev#one-time-start) or reboot the system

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

#### Setup

```sh
git clone https://github.com/alena-bartosh/speaking-eye.git && \
cd speaking-eye && \
make install
```

#### Change config

When the user installs Speaking Eye with `pip install`, it copies its `.desktop` file into ```~/.local/share/applications``` and adds icon into ```~/.local/share/icons/hicolor/scalable/apps```. So further adding (with first run) `.desktop` file into ```~/.local/config/autostart``` leads to auto start activation.

In dev installation we skip these steps. Thus, [config](https://github.com/alena-bartosh/speaking-eye/blob/master/src/speaking_eye/config/config.yaml) should be changed a little. It is also a good opportunity to customize it for yourself. :upside_down_face:

```
autostart: false  # please change true to false to prevent copying errors
```

Instead of this, auto start can be set using `systemd` (see next steps).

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

#### See another supported commands

```sh
make
```

### Quick installation guide for dev

[![speaking-eye installation](https://img.youtube.com/vi/x2HaQlQTiTM/0.jpg)](https://youtu.be/x2HaQlQTiTM)