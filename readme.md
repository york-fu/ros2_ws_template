# ros2_ws

## install

- ros-\<distro\>

- ros-\<distro\>-ros2-control
  ```
  sudo apt install ros-<distro>-ros2-control
  ```

- download repos
  ```
  cd ros2_ws/
  vcs import src < dev.repos
  ```

## build

- build all packages

  ```
  colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
  ```

  or

  ```
  colcon build --cmake-args -DCMAKE_BUILD_TYPE=RelWithDebInfo
  ```

- build the specified package

  ```
  colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release --packages-up-to <package1_name> <package2_name>
  ```

## run

```
#
```
