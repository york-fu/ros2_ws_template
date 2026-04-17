# ros2_ws_template

## depend

- ros-\<distro\>
- ros-\<distro\>-ros2-control

## build

```
vcs import < dev.repos
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
```

or

```
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release --packages-up-to <package1_name> <package2_name>
```

## run

```
#
```
