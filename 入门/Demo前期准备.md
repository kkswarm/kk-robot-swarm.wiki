# 功能演示前期准备

本教程将会引导读者完成功能复现的前期准备工作，以确保功能的顺利运行。

# 环境准备

1. 确保已经成功安装 [安装及编译](https://github.com/kkswarm/kk-robot-swarm/wiki/安装及编译)
   
2. 确保已经成功 [场地搭建](https://github.com/kkswarm/kk-robot-swarm/wiki/场地搭建)

3. 确保已经成功 [相机校准](https://github.com/kkswarm/kk-robot-swarm/wiki/相机校准)

4. 确保已经成功 [网络设置](https://github.com/kkswarm/kk-robot-swarm/wiki/设置路由器)
   
5. 根据实际环境情况，设置好海康威视相机的参数。由于场地的不同(主要是 **光照**)。在进行二次开发或者复现功能的时候，
可能会存在失败的情况，例如：无法识别到二维码。
<blockquote style="background-color:#fff7d0;border-left:.5rem solid #e7c000;color: #4e5969;padding-bottom: 15px;">
<p style="font-weight: 600;color:#b29400">注意</p>

此步骤仅需设置一次，但是如果更改了环境(特别是 **光照前后变化明显** )，例如：同一间场地，同样的灯光，在白天和晚上的光照是不一样的。但是需要重新设置以满足新环境

</blockquote>


调整相机参数步骤如下：

1. 打开终端，输入以下命令
```bash
cd /opt/MVS/bin
./MVS.sh
```
此时将会启动海康威视的操作界面，如图1所示：

<span style="display: flex; flex-direction: column; width: 55%">
    <img src = https://qiniu.md.amovlab.com/img/m/202206/20220609/1529298816925102823079936.png>
 <p style="text-align: center">
    图1 海康威视相机界面
 </p>
</span>

2. 可以看到当前连接的设备是 `USB` 方式，以及相机型号为 `MV-CA013-21UM`。将鼠标放置在相机型号上，将会出现一个 **连接** 的符号，点击连接。然后在中间的区域的菜单上点击 **采集** 按钮。如图2所示：

<span style="display: flex; flex-direction: column; width: 55%">
    <img src = https://qiniu.md.amovlab.com/img/m/202206/20220615/1456331860326558036754432.gif>
 <p style="text-align: center">
    图2 连接相机
 </p>
</span>

3. 点击右边界面菜单栏上的 `Common` 字样，进入相机的详细配置。如图3所示：
   
<span style="display: flex; flex-direction: column; width: 55%">
    <img src = https://qiniu.md.amovlab.com/img/m/202206/20220609/1536287871373879254548480.png>
 <p style="text-align: center">
    图3 配置界面
 </p>
</span>

通过调节

- Exposure Time (曝光时间)
- Gain (增益)
- Gamma (伽马)

等参数，让图像采集区域采集的图像的 **对比度** 明显。这个需要根据具体的场地光照去调节参数。

当调节好相机参数以后，可以打开`rviz`，启动定位系统，用键盘控制小车在场地移动，观察是否都能识别。具体步骤如下：

1. 启动 roscore
```bash
roscore
```

2. 启动相机界节点
<blockquote style="background-color:#fff7d0;border-left:.5rem solid #e7c000;color: #4e5969;padding-bottom: 15px;">
<p style="font-weight: 600;color:#b29400">注意</p>

启动前，务必关闭海康威视自带的相机界面。否则将会产生冲突

</blockquote>

```bash
rosrun camtoros camtoros
```

3. 启动通信节点
```bash
rosrun tcp_communication tcpDriverNode
```

4. 启动定位系统
```bash
roslaunch apriltag_ros continuous_detection.launch
roslaunch global_vision start.launch
```

5. 打开rviz
```bash
roscd camtoros/config
rviz -d tf.rviz
```

6. 启动键盘控制节点
```bash
python2 ~/kk-robot-swarm/swarm_control.py
```

控制小车在场地中移动。观察rviz中是否出现坐标系断连或者卡顿的情况
