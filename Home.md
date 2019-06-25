Baxter机器人实验操作指示书
# 概览
Baxter是一款研究型协作机器人，具有两只7自由度机械臂，安装有多种传感器。本实验指示书将带领你完成对Baxter的入门。

>Baxter is a humanoid, anthropomorphic robot sporting two seven degree-of-freedom arms and state-of-the-art sensing technologies, including force, position, and torque sensing and control at every joint, cameras in support of computer vision applications, integrated user input and output elements such as a head-mounted display, buttons, knobs and more.
## 你需要/将会学会什么？
* Linux简单操作
* ROS入门
* Baxter程序编写入门（Python/C++）

***
下面的内容放到“软硬件配置”这章
# 开始之前 
## 安装 
在进行实验之前，需要安装必要的软件。

本实验将运行在Ubuntu14.04系统下，使用indigo版本的ROS，和其他一些辅助软件。实验室电脑已经配置好环境。
### 操作系统
[[Ubuntu 14.04 安装]] 或者按照[官网](https://help.ubuntu.com/community/GraphicalInstall)的指示

[[使用Baxter需要的一点Linux操作指导]]
### ROS
按照[官网](http://sdk.rethinkrobotics.com/wiki/Workstation_Setup)的指示安装indigo版本ROS。如果包下载较慢，可以考虑[[更换镜像源 XXX]]

### Baxter SDK
按照[官网 XXX]的指示安装Baxter SDK。之前的版本有gazebo的BUG，但是现在应该已经更新了。
### 其他软件
## ROS基础
如果有充裕的时间，建议在[]跟随官方教程自己动手操作一次，加深印象。[实验楼]这个网站有翻译的比较好的中文。

[[简略的ROS入门]]

## 初识Baxter 
### Hello Baxter 
[官方wiki XXX]

官方wiki是一个很好的帮手。[Python API | XXX]

记得每次使用要改baxter.sh里的IP地址
### 仿真的使用 
Baxter支持仿真环境，可以使用gazebo等仿真软件

```unix
$ cd ros_ws
$ ./baxter.sh sim
```

即可进入仿真环境
