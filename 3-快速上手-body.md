# 制作第一个服装 MOD

准备一件已绑定骨架、有权重和 UV 的服装，以及一张正方形基础色图。第一次先用不透明材质，关闭「导出时使用组合底模」，方便后续对照。

| 阶段 | 操作 | 完成标志 |
|---|---|---|
| [1 目标](https://github.com/chihya72/gakumas-modding/wiki/4-%E9%98%B6%E6%AE%B51-%E7%9B%AE%E6%A0%87%E4%B8%8E%E5%8F%82%E7%85%A7) | 选「身体」，按名称搜索目标，例如美铃「海奏摇篮曲」。点「从资源库导入目标参照」 | 场景出现原版网格和骨架 |
| [2 模型](https://github.com/chihya72/gakumas-modding/wiki/5-%E9%98%B6%E6%AE%B52-%E4%BD%9C%E8%80%85%E6%A8%A1%E5%9E%8B) | 对齐作者模型与参照，设置活动 UV，应用旋转和缩放。选自己的网格，点「确认并使用这个作者模型」 | 作者网格仍有 Armature 修改器和权重 |
| [3 材质](https://github.com/chihya72/gakumas-modding/wiki/6-%E9%98%B6%E6%AE%B53-%E6%9D%90%E8%B4%A8%E4%B8%8E%E8%B4%B4%E5%9B%BE) | 填 t0，逐槽选择材质类型。没有自制 t1、t4 时开启「中性 t1/t4」。点「生成游戏材质贴图」 | 生成结果已回填，皮肤槽分类正确 |
| [4 骨架](https://github.com/chihya72/gakumas-modding/wiki/7-%E9%98%B6%E6%AE%B54-%E9%AA%A8%E6%9E%B6%E4%B8%8E%E7%89%A9%E7%90%86) | 点「扫描源骨骼」，处理未决定的骨组，再点「量对齐与跨关节权重带」 | 红色提示已处理，肩、肘、膝弯曲正常 |
| [5 导出](https://github.com/chihya72/gakumas-modding/wiki/8-%E9%98%B6%E6%AE%B55-%E6%A3%80%E6%9F%A5%E4%B8%8E%E5%AF%BC%E5%87%BA) | 填唯一标识、名称、作者和输出目录。核对模板，点「导出并打包 bundle」 | 同一目录内生成 `mod.json` 和主 `.bundle` |

描边在导出时自动写入。保留原版参照、作者工程和 `bundle-src`，按[安装步骤](https://github.com/chihya72/gakumas-modding/wiki/1-%E5%AE%89%E8%A3%85%E4%B8%8E%E8%B5%84%E6%BA%90)将成品放进游戏。

## 第一次进游戏看什么

- 正面、背面、侧面检查位置、脖子色差、描边和露出的内层。
- 抬臂、弯肘、行走和转身，检查关节撕裂、穿模及装饰物摆动。
- 从换装回到主页，再关闭和开启 MOD，确认原版和替换模型都能显示。

保留这版成品。之后每次只加一种效果，出问题时按[症状排查](https://github.com/chihya72/gakumas-modding/wiki/11-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E4%B8%8E%E6%8E%92%E9%94%99)。

[返回目录](https://github.com/chihya72/gakumas-modding/wiki/Home) · [下一篇　目标与原版参照](https://github.com/chihya72/gakumas-modding/wiki/4-%E9%98%B6%E6%AE%B51-%E7%9B%AE%E6%A0%87%E4%B8%8E%E5%8F%82%E7%85%A7)
