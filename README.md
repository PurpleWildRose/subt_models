This repository holds the [Gazebo](http://gazebosim.org) model database.

Learn more about the database [here](http://gazebosim.org/tutorials?tut=model_structure&cat=build_robot).

Learn how to contribute models [here](http://gazebosim.org/tutorials?tut=model_contrib&cat=build_robot).

# Download
```
sudo apt install git-lfs
git clone https://github.com/PurpleWildRose/subt_models.git
```

# Commit
```
# 只是想在本地恢复 .dae 实体文件

# 先确认 LFS 文件
git lfs ls-files

# 然后下载
git lfs pull

# 检查
xmllint ?.dae
```

# 双显卡笔记本强制 NVIDIA 独显
Ubuntu 笔记本 Intel 核显 + NVIDIA 独显，默认会分配图形程序给核显，导致 GPU 利用率极低

## 方案 1

```
# 切换默认渲染显卡为nvidia
sudo prime-select nvidia

# 必须注销/重启系统才生效
sudo reboot
```

## 方案 2

每次开仿真终端先执行

```
export __NV_PRIME_RENDER_OFFLOAD=1
export __GLX_VENDOR_LIBRARY_NAME=nvidia
export LIBGL_ALWAYS_SOFTWARE=0
# 再启动PX4仿真
make px4_sitl_default gazebo
```
