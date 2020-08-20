# 当前托管项目分支如下

`remotes/origin/HEAD -> origin/master`

`remotes/origin/master` ： 该部分代码完全来自于shadow源码，连接如下：[tencent shadow](https://git.code.tencent.com/Tencent_Open_Source/Shadow)

`remotes/origin/public_master` ： 由于轮播项目需要去，对shadow中的接口进行扩充，并实现相关类，此分支为当前项目实现的基础。

`remotes/origin/public_tliveplugin`：该分支为轮播目前实现插件化相关部分的改写，完善so资源的解压加载过程

`remotes/origin/public_tliveplugin_single_process`：该分支在实现轮播插件的基础上，获取完整版shadow加载。实现获取加载插件的classLoader

`remotes/origin/public_shadow_single_process`：该分支处理为实现shadow插件化方案中，增加获取插件中classLoader

分支继承关系：

master
  |
  |________public_master
               |
               |————---- public_tliveplugin
               |                  |__________public_tliveplugin_single_process
               |                  
               |________ public_shadow_single_process      
  





