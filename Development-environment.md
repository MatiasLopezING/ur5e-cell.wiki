# Development environment

Target: Ubuntu 24.04, ROS 2 Jazzy, Gazebo Harmonic. On Windows this runs inside
WSL2.

**ROS is installed natively inside WSL, not in the container.** WSLg opens RViz
and Gazebo windows with no configuration, which matters a great deal in the
first week. The Dockerfile still exists and CI builds it on every push, so it
cannot rot and the "runs on any machine" claim stays true.

## 1 · Ubuntu 24.04

From PowerShell:

```
wsl -l -v
```

If Ubuntu-24.04 is not listed:

```
wsl --install -d Ubuntu-24.04
wsl --set-default Ubuntu-24.04
```

Several distributions can coexist. Confirm inside Ubuntu with `lsb_release -a`.

## 2 · Apt sources

This changed recently and is the most common reason an older guide fails. The
key is no longer added by hand; a package configures the repositories and keeps
them current.

```
sudo apt update && sudo apt install -y locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

sudo apt install -y software-properties-common curl
sudo add-apt-repository universe

export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```

Known Ubuntu 24.04 trap: if the apt sources carry only the base `noble` suite,
installing `ros-dev-tools` hits a dependency conflict.

```
grep Suites /etc/apt/sources.list.d/ubuntu.sources
```

It must read `Suites: noble noble-updates noble-backports`. If a suite is
missing, edit the file and then run
`sudo apt clean && sudo apt update && sudo apt full-upgrade -y`.

## 3 · ROS 2 and the robot stack

Several gigabytes of download.

```
sudo apt update
sudo apt install -y ros-dev-tools
sudo apt install -y ros-jazzy-desktop

sudo apt install -y \
  ros-jazzy-ur \
  ros-jazzy-ur-description \
  ros-jazzy-ur-simulation-gz \
  ros-jazzy-moveit \
  ros-jazzy-ros-gz \
  ros-jazzy-gz-ros2-control \
  ros-jazzy-ros2-control \
  ros-jazzy-ros2-controllers

echo 'source /opt/ros/jazzy/setup.bash' >> ~/.bashrc
```

`ros-jazzy-ros-gz` is what pulls in Gazebo Harmonic.

## 4 · First check

Open a **new** terminal, then:

```
ros2 launch ur_description view_ur.launch.py ur_type:=ur5e
```

A UR5e in RViz with working joint sliders means the environment is done.

## 5 · The workspace

The project must live on the Linux filesystem, never under `/mnt/c/`. Building
across the Windows filesystem from WSL is five to ten times slower, because
colcon touches thousands of small files.

```
mkdir -p ~/dev && cd ~/dev
git clone <repo-url> ur5e-cell
cd ur5e-cell
colcon build --symlink-install
source install/setup.bash
```

Open it in VS Code with `code .` from that terminal; the Remote WSL extension
connects on its own.

## 6 · Gazebo with its window detached

The server and the window are separate processes, and keeping them separate is
worth the extra terminal. Start the cell with no window:

```
ros2 launch cell_bringup cell_gazebo.launch.py gazebo_gui:=false
```

Physics runs regardless. The server is launched with `-r`, so `/clock` advances
with no window attached and the whole sequence can be run and measured
headless. Attach a window to the running server whenever one is wanted:

```
gz sim -g --force-version 8
```

A window that dies then costs a window, not the run. On a machine with no GPU
that is the difference between losing a measurement and losing nothing.

**Never build while the simulation is running.** `--symlink-install` points the
installed files at the source tree, so `colcon build` replaces files underneath
a live process and takes Gazebo down with it, usually leaving orphan `gz sim`
processes that make the next launch fail. Stop everything first.

Screenshots taken from the window land in `~/.gz/gui/pictures/`, with colons in
their names. Rename them when copying to a Windows folder, since colons are not
valid there.

## Troubleshooting

| Symptom | Cause, almost always | Fix |
|---|---|---|
| `ros2: command not found` | Environment not sourced | `source /opt/ros/jazzy/setup.bash` |
| `libsdformat14.so.14: cannot open shared object file` | Packages installed in a terminal that already had ROS sourced | Open a new terminal. Gazebo vendor packages install under `/opt/ros/jazzy/opt/<name>_vendor/lib` and add that path only when sourced |
| No window appears at all | WSLg wedged | `wsl --shutdown` from PowerShell, then re-enter |
| `colcon build` takes forever | Workspace is under `/mnt/c/` | Move it to `~/dev/` |
| Dependency conflict on `ros-dev-tools` | `noble-updates` or `noble-backports` missing | Section 2 |
| Gazebo renders black or at a few frames per second | Software rendering under WSL | Lower the quality, or run with `gazebo_gui:=false` and watch in RViz |
| Gazebo's window opens tiny, titled `[WARN:COPY MODE]` | Window geometry saved during an unclean exit, compounded by WSLg copying frames in software | `rm ~/.gz/sim/8/gui.config`, and start the window separately as in section 6 |
| Gazebo does not appear, or the next launch hangs | Orphan processes from an earlier run | `pkill -9 -f "gz sim"; pkill -9 -f ruby`, then confirm with `ps aux \| grep gz` |
| Gazebo dies in the middle of a session | `colcon build` was run while it was live | Section 6 |
| Forgotten sudo password in WSL | WSL never asks for it on entry | From PowerShell: `wsl -d Ubuntu-24.04 -u root`, then `passwd <user>` |
