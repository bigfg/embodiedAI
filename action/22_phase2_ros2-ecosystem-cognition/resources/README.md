# 22 - 学习资源索引

## 需要克隆的仓库

```bash
# ROS2 官方教程代码
git clone --depth 1 https://github.com/ros2/ros2_documentation.git

# ROS2 示例
git clone --depth 1 https://github.com/ros2/examples.git
```

## 安装（Docker 方式最快）

```bash
# ROS2 Humble Docker
docker run -it --rm osrf/ros:humble-desktop bash
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [ROS2 官方教程](https://docs.ros.org/en/humble/Tutorials.html) | 入门教程 | P0 |
| [ROS2 Concepts](https://docs.ros.org/en/humble/Concepts.html) | 核心概念 | P0 |
| [ROS2 Design](https://design.ros2.org/) | 设计文档 | P2 |

## 重点学习（不需要全学）

需要掌握：
- Node / Topic / Service / Action 四种通信模式
- Launch 系统（多节点编排）
- Managed Node 生命周期

不需要深入：
- 传感器驱动
- URDF / 运动学
- Navigation / SLAM 算法
