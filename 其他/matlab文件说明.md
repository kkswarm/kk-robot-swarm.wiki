# matlab文件说明
matlab文件下有 `axxx.slx`、`bxxxx.slx`、`cxxxx.slx`三种类型的仿真文件。其中：

- a 开头的文件表示matlan纯仿真模块，例如：`a1_waypoint.slx`
- b 开头的文件表示matlab+ros仿真模块，该类文件中引入了ROS仿真
- c 开头的文件表示真车使用的代码，该类文件用于生成ROS代码并部署到真实物理环境中