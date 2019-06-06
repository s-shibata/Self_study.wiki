## ROSのインストール
[ROS Kinetic install](http://wiki.ros.org/kinetic/Installation/Ubuntu)

[Ubuntu 16.04LTSにROS Kineticをインストールする](https://qiita.com/proton_lattice/items/6b26ee3a4f84776db7b7)

## ROSのファイルシステム
### チュートリアルのインストール
`sudo apt install ros-kinetic-ros-tutorials`

### rospackを使う
example:
`rospack find roscpp`

### [kinetic用のワークスペースを作成](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)
- workspaceの作成

   `mkdir -p ~/catkin_ws/src`

   `cd ~/catkin_ws/src`

   `catkin_init_workspace`