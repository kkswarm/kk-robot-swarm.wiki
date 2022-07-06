# 单车pure_pursuit功能演示(C++)演示

本教程将会引导读者完成 单车边界回弹功能 的演示。在使用此功能之前，确保已经完成了[安装及编译](https://github.com/kkswarm/kk-robot-swarm/wiki/安装及编译)

<blockquote style="background-color:#f3f5f7;border-left:.5rem solid #42b983;color: #215d42;padding-bottom: 15px;">
<p style="font-weight: 600;color:#004050">提示</p>

启动此Demo前，请关闭所有终端
</blockquote>


1. 打开终端，输入命令，启动 `roscore` ：
```bash
roscore
```

2. 启动相机驱动。打开终端，输入命令：
```bash
rosrun camtoros camtoros
```

3. 启动二维码检测功能包。打开终端，输入命令：
```bash
roslaunch apriltag_ros continuous_detection.launch
```

4. 将1号小车开机，放置在场地的任意位置

<blockquote style="background-color:#f3f5f7;border-left:.5rem solid #42b983;color: #215d42;padding-bottom: 15px;">
<p style="font-weight: 600;color:#004050">提示</p>

小车连接需要大概3-5s时间
</blockquote>

5. 启动通信节点。打开终端，输入命令：
```bash
rosrun tcp_communication tcpDriverNode
```

<span style="display: flex; flex-direction: column; width: 40%">
    <img src = https://qiniu.md.amovlab.com/img/m/202206/20220615/1510031538892371066781696.png>
 <p style="text-align: center">
    图1 连接成功界面
 </p>
</span>

<blockquote style="background-color:#f3f5f7;border-left:.5rem solid #42b983;color: #215d42;padding-bottom: 15px;">
<p style="font-weight: 600;color:#004050">提示</p>

你也可以双击打开 `kk-robot-swarm/kkSwarm state.AppImage`小车状态监视软件，查看小车连接情况。如下图所示：

<span style="display: flex; flex-direction: column; width: 50%">
    <img src = https://qiniu.md.amovlab.com/img/m/202206/20220624/1655596168334532274454528.png>
 <p style="text-align: center">
    小车状态检测
 </p>
</span>

</blockquote>

<blockquote style="background-color:#fff7d0;border-left:.5rem solid #e7c000;color: #4e5969;padding-bottom: 15px;">
<p style="font-weight: 600;color:#b29400">注意</p>

`connfd` 为文件描述符，由系统随机分配。以实际使用为准

</blockquote>

6. 启动定位系统节点。

    首先打开代码 `kk-robot-swarm/global_vision/include/global_vision/odomPub.hpp`文件，在代码第47行，将 `car_total_num` 的数量改为 `1`

    然后打开终端进行编译，输入：
    ```bash
    cd ~/kk-robot-swarm
    catkin_make
    ```
    
    接着打开 `kk-robot-swarm/global_vision/launch/start.launch`文件，
    只保留和1号车相关的`node`，其余全部注释，如下所示：
    ```xml
    <launch>
        <node pkg="global_vision" type="odometryPub" respawn="false" name="odometryPub" output="screen">
        </node>
        <!-- tf publisher -->
        <!-- matrix (1, 0, 0, 0, -1, 0, 0, 0, -1) -->
        <node pkg="tf" type="static_transform_publisher" name="map_hik_broadcaster" args="0 2 4 1 0 0 0 map hik_camera 100" />

        <node pkg="tf" type="static_transform_publisher" name="odom_broadcaster_1" args="0 0 0 0 0 0 map robot_1/odom 100" />
        <node pkg="tf" type="static_transform_publisher" name="tag_base_broadcaster_1" args="0 0 0 1 0 0 0 tag_1 robot_1/base_link 100" />

        <!-- <node pkg="tf" type="static_transform_publisher" name="odom_broadcaster_2" args="0 0 0 0 0 0 map robot_2/odom 100" />
        <node pkg="tf" type="static_transform_publisher" name="tag_base_broadcaster_2" args="0 0 0 1 0 0 0 tag_2 robot_2/base_link 100" />

        <node pkg="tf" type="static_transform_publisher" name="odom_broadcaster_3" args="0 0 0 0 0 0 map robot_3/odom 100" />
        <node pkg="tf" type="static_transform_publisher" name="tag_base_broadcaster_3" args="0 0 0 1 0 0 0 tag_3 robot_3/base_link 100" />

        <node pkg="tf" type="static_transform_publisher" name="odom_broadcaster_4" args="0 0 0 0 0 0 map robot_4/odom 100" />
        <node pkg="tf" type="static_transform_publisher" name="tag_base_broadcaster_4" args="0 0 0 1 0 0 0 tag_4 robot_4/base_link 100" />

        <node pkg="tf" type="static_transform_publisher" name="odom_broadcaster_5" args="0 0 0 0 0 0 map robot_5/odom 100" />
        <node pkg="tf" type="static_transform_publisher" name="tag_base_broadcaster_5" args="0 0 0 1 0 0 0 tag_5 robot_5/base_link 100" />

        <node pkg="tf" type="static_transform_publisher" name="odom_broadcaster_6" args="0 0 0 0 0 0 map robot_6/odom 100" />
        <node pkg="tf" type="static_transform_publisher" name="tag_base_broadcaster_6" args="0 0 0 1 0 0 0 tag_6 robot_6/base_link 100" />

        <node pkg="tf" type="static_transform_publisher" name="odom_broadcaster_7" args="0 0 0 0 0 0 map robot_7/odom 100" />
        <node pkg="tf" type="static_transform_publisher" name="tag_base_broadcaster_7" args="0 0 0 1 0 0 0 tag_7 robot_7/base_link 100" />

        <node pkg="tf" type="static_transform_publisher" name="odom_broadcaster_8" args="0 0 0 0 0 0 map robot_8/odom 100" />
        <node pkg="tf" type="static_transform_publisher" name="tag_base_broadcaster_8" args="0 0 0 1 0 0 0 tag_8 robot_8/base_link 100" />

        <node pkg="tf" type="static_transform_publisher" name="odom_broadcaster_9" args="0 0 0 0 0 0 map robot_9/odom 100" />
        <node pkg="tf" type="static_transform_publisher" name="tag_base_broadcaster_9" args="0 0 0 1 0 0 0 tag_9 robot_9/base_link 100" />

        <node pkg="tf" type="static_transform_publisher" name="odom_broadcaster_10" args="0 0 0 0 0 0 map robot_10/odom 100" />
        <node pkg="tf" type="static_transform_publisher" name="tag_base_broadcaster_10" args="0 0 0 1 0 0 0 tag_10 robot_10/base_link 100" /> -->
    </launch>
    ```
     最后启动定位系统。打开终端，输入命令：
```bash
roslaunch global_vision start.launch
```

7. 打开 rviz。打开终端，输入命令：
```bash
roscd camtoros/config
rviz -d tf.rviz
```

8. 在rviz中加载航点。
   首先打开 `kk-robot-swarm/src/swarm/waypoint_loader/launch/waypoint_loader.launch`文件。保留1号车的路径，其余均注释。如下所示：
   ```xml
   <?xml version="1.0"?>
    <launch>
        <node pkg="waypoint_loader" type="waypoint_loader.py" name="waypoint_loader_1" output="screen">
            <param name="path" value="$(find waypoint_loader)/waypoints/five_star.csv" />
            <param name="velocity" value="0.2" />
            <remap from="/path" to="/robot_1/path" />
        </node>

        <!-- <node pkg="waypoint_loader" type="waypoint_loader.py" name="waypoint_loader_2" output="screen">
            <param name="path" value="$(find waypoint_loader)/waypoints/robot_2.csv" />
            <param name="velocity" value="0.2" />
            <remap from="/path" to="/robot_2/path" />
        </node>

        <node pkg="waypoint_loader" type="waypoint_loader.py" name="waypoint_loader_3" output="screen">
            <param name="path" value="$(find waypoint_loader)/waypoints/five_star.csv" />
            <param name="velocity" value="0.2" />
            <remap from="/path" to="/robot_3/path" />
        </node> -->
    </launch>
   ```

   然后打开 `kk-robot-swarm/src/swarm/waypoint_loader/waypoints/` 文件夹。在该文件夹下可以看到预定义的航点信息。

   最后打开终端，输入命令：
```bash
roslaunch waypoint_loader waypoint_loader.launch
```

9. 启动pure_pursuit功能包。
    打开 `kk-robot-swarm/src/swarm/pursuit/launch/pure_pursuit.launch`文件，将2号和3号车相关注释。如下所示：

    ```xml
    <launch> 

        <arg name="name_1" default="robot_1"/>
        <!-- <arg name="name_2" default="robot_2"/>
        <arg name="name_3" default="robot_3"/> -->
        
        <!-- Pure pursuit path tracking -->
        <node pkg="pure_pursuit" type="pure_pursuit" name="controller_1" output="screen">
        <rosparam file="$(find pure_pursuit)/config/$(arg name_1).yaml" command="load"/>
            <remap from="path_segment" to="$(arg name_1)/path"/>
            <remap from="odometry" to="$(arg name_1)/pose"/>
            <remap from="cmd_vel" to="$(arg name_1)/cmd_vel"/>
        </node>
        <!-- add more params and nodes-->

        <!-- <node pkg="pure_pursuit" type="pure_pursuit" name="controller_2" output="screen">
        <rosparam file="$(find pure_pursuit)/config/$(arg name_2).yaml" command="load"/>
            <remap from="path_segment" to="$(arg name_2)/path"/>
            <remap from="odometry" to="$(arg name_2)/pose"/>
            <remap from="cmd_vel" to="$(arg name_2)/cmd_vel"/>
        </node>

        <node pkg="pure_pursuit" type="pure_pursuit" name="controller_3" output="screen">
            <rosparam file="$(find pure_pursuit)/config/$(arg name_3).yaml" command="load"/>
            <remap from="path_segment" to="$(arg name_3)/path"/>
            <remap from="odometry" to="$(arg name_3)/pose"/>
            <remap from="cmd_vel" to="$(arg name_3)/cmd_vel"/>
        </node> -->
  
    </launch>
    ```
    打开终端，输入命令：
```bash
roslaunch pure_pursuit pure_pursuit.launch
```

10. 停车。首先 **关闭第9步** 的程序，然后打开终端，输入：
```bash
rosrun global_vision stop
```

# 视频演示

<blockquote style="background-color:#f3f5f7;border-left:.5rem solid #42b983;color: #215d42;padding-bottom: 15px;">
<p style="font-weight: 600;color:#004050">提示</p>

如果无法播放视频，按下 `ctrl` + `F5` 刷新一下缓存即可
</blockquote>

<video width="1920" height="1080" controls autoplay>
    <source src="https://video.amovlab.com/kkswarm_wiki_video/five_start.mp4" type="video/mp4">
</video>