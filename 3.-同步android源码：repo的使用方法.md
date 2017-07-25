android源码统一使用repo进行同步，这个工具是Google提供的，可以算是git的增强脚本，底层还是git，所以知道点git基础使用还是很有帮助的（虽然不会也没什么大关系）。


## 1. 安装repo

`sudo wget https://storage.googleapis.com/git-repo-downloads/repo -O /usr/bin/repo`

为了方便使用，我这里直接把repo安装到/usr/bin目录下了。


## 2. 创建源码目录

```
mkdir -p ~/android/sudamod
cd ~/android/sudamod
```


## 3. repo初始化（下载核心清单文件）

`repo init -u git://github.com/SudaMod/android.git -b sm-3.1`


## 4. 下载我整理好的z2特定清单文件

```
mkdir -p .repo/local_manifests
cd .repo/local_manifests
wget https://raw.githubusercontent.com/wzv5/android_device_zuk_z2_plus/sm-3.1/z2_sm_manifest.xml
```


## 5. 开始同步

`repo sync -c -f -j8 --force-sync --no-clone-bundle`

整个同步过程可能会持续3个小时或更长时间，有时1天也难以完成，请耐心等待。
如果网络有问题，比如科学上网不稳定，可能会出错，这时重新执行同步命令即可，会自动跳过已下载的内容。
