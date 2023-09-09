# EasyGhost

# 简介
简单易用的残影系统.
附带2个残影shader.

[ [示例](https://kumokyaku.github.io/EasyGhostDemo/) | [反馈](https://github.com/KumoKyaku/EasyGhostDemo/issues) | [Wiki](https://github.com/KumoKyaku/EasyGhostDemo/wiki) ]

---

- EasyGhost可以按照时间或者距离自动生成残影.    
  ![image-20210916100844879](README.assets/image-20210916100844879.png)  
- 可以在游戏对象上配置残影生成参数, 也可以对同一个游戏对象的不同mesh配置不同的参数.  
  ![image-20210916100937635](README.assets/image-20210916100937635.png)  
- 支持淡出.
- 一行代码即可对任意游戏对象生成残影.   	
  `Ghost.NewGhost(gameObject);`
- 附带shader仅支持urp,在其他渲染管线中可以设置默认残影shader和材质.
- 支持特定的与Mesh有关的VFX特效.
- 支持编辑器烘焙残影 MenuItem：GameObject/Effects/EasyGhost/Bake
- 支持SRP Batcher


# 如何使用

1. 在想要生成残影的gameobject上添加EasyGhost.默认残影效果.
2. 如果想控制残影效果,添加EasyGhostOption.
3. 一个gameobject可以添加多个EasyGhostOption,每个EasyGhostOption对当前节点和子节点有效.  
![image-20210916110005581](README.assets/image-20210916110005581.png)

# 视频教程
- https://www.bilibili.com/video/BV18F411Z7Rj/
- https://youtu.be/75MhKTTkw7o


---
---

# 脚本

| 脚本            | 成员             | 说明                                                         |
| --------------- | ---------------- | ------------------------------------------------------------ |
| EasyGhost       | Mode             | 时间模式距离模式                                             |
|                 | OnlyCreateOnMove | 时间模式中有效.  只有大于时间间隔,并且游戏发生位移才创建残影. |
|                 | Interval         | 时间模式中有效.  生成残影的时间间隔.                         |
|                 | Distance         | 距离模式中有效.   游戏对象每移动一段位移生成一个残影.        |
|                 |                  |                                                              |
| EasyGhostOption | Exclude          | Exclude中的renderer被排除在外,不会生成残影.                  |
|                 | UseMainTex       | 生成残影时是否使用原材质的主帖图.                            |
|                 | GhostMaterial    | 生成残影使用的材质.                                          |
|                 | Duration         | 残影的持续时间.持续时间中包含了淡出时间.                     |
|                 | Fadeout          | 残影的淡出时间,需要残影shader支持.                           |



# API

| 类             | 成员          | 说明                                                         |
| -------------- | ------------- | ------------------------------------------------------------ |
| Ghost          | NewGhost      | 生成残影,参数与EasyGhostOption一致.                          |
|                | TemplateMat   | 在使用NewGhost函数生成残影,并且没有设置材质参数时,会使用这个默认材质. 使用EasyGhostOption,并且没有指定材质,不会使用这个材质. |
|                | UpdateFadeout | 由EasyGhostTimer调用,更新淡出效果.                           |
|                | StartTime     | 残影的生成时间,使用Time.time.                                |
|                | PostNewGhost  | 生成残影后调用,用于用户扩展.                                 |
| Generator      | NewGhost      | 生成残影,参数与EasyGhostOption一致.可以定义自己的Ghost类型,可以封装自己的生成残影方法. |
| IGhostOption   |               | 参数抽象接口.  用户可以定义自己的参数,并使用Ghost.PostNewGhost, 方便关联其他特效和声音. |
| EasyGhostTimer |               | 残影计时器,用于淡出和销毁残影,不需要用户手动挂载.            |



# 注意事项

- 如果打包后残影材质找不到,需要将材质变体添加到Preloaded中.  
![image-20210916112335936](README.assets/image-20210916112335936.png)
- 如果shader溶解效果失效,检查模型是否含有uv.
- HDRP中如果效果不正确，使用ShaderGraph打开shader，并重新保存即可.

# 联系方式
- 邮箱： 479813005@qq.com

