# GakumasMI 使用手册

适用环境为 DMM Windows x64、Blender 4.2 / 4.5。制作端沿用 **GakumasMI 1.10.0 RC4**，游戏端按 **Runtime 1.3.0 RC5** 说明。两者均为候选版，公开下载的稳定版可能缺少下述功能。

| 你想做什么 | 从这里开始 |
|---|---|
| 玩别人做好的 MOD | [安装 Runtime、放入成品、切换服装](https://github.com/chihya72/gakumas-modding/wiki/1-%E5%AE%89%E8%A3%85%E4%B8%8E%E8%B5%84%E6%BA%90)。只需游戏和配套文件 |
| 制作第一件衣服 | [设置资源库](https://github.com/chihya72/gakumas-modding/wiki/2-%E6%8F%92%E4%BB%B6%E8%B4%9F%E8%B4%A3%E4%BB%80%E4%B9%88) → [按名称选款](https://github.com/chihya72/gakumas-modding/wiki/14-%E6%8A%93%E5%B8%A7%E4%B8%8E%E6%A8%A1%E5%9E%8B%E6%9F%A5%E6%89%BE) → [完成第一次导出](https://github.com/chihya72/gakumas-modding/wiki/3-%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B-body) |
| 从旧版升级 | [迁移工程与成品](https://github.com/chihya72/gakumas-modding/wiki/17-%E6%97%A7%E5%B7%A5%E7%A8%8B%E8%BF%81%E7%A7%BB%E4%B8%8E%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9) |
| 排查皮肤变黑、切换无效或物理抖动 | [按现象查日志](https://github.com/chihya72/gakumas-modding/wiki/11-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E4%B8%8E%E6%8E%92%E9%94%99) |

**RC5 的变化**　游戏内的「MOD 管理」有服装和发型两页。当前角色穿着目标服装时，整对象与物理融合包可尝试直接切换，必要时由游戏重建角色。原生物理融合仍为实验功能。

## 安装与入门
- [01　安装、启用与切换 MOD](https://github.com/chihya72/gakumas-modding/wiki/1-%E5%AE%89%E8%A3%85%E4%B8%8E%E8%B5%84%E6%BA%90)
- [02　下载和设置资源库](https://github.com/chihya72/gakumas-modding/wiki/2-%E6%8F%92%E4%BB%B6%E8%B4%9F%E8%B4%A3%E4%BB%80%E4%B9%88)
- [03　按名称查找目标模型](https://github.com/chihya72/gakumas-modding/wiki/14-%E6%8A%93%E5%B8%A7%E4%B8%8E%E6%A8%A1%E5%9E%8B%E6%9F%A5%E6%89%BE)
- [04　制作第一个服装 MOD](https://github.com/chihya72/gakumas-modding/wiki/3-%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B-body)

## 五阶段制作
- [05　目标与原版参照](https://github.com/chihya72/gakumas-modding/wiki/4-%E9%98%B6%E6%AE%B51-%E7%9B%AE%E6%A0%87%E4%B8%8E%E5%8F%82%E7%85%A7)
- [06　作者模型](https://github.com/chihya72/gakumas-modding/wiki/5-%E9%98%B6%E6%AE%B52-%E4%BD%9C%E8%80%85%E6%A8%A1%E5%9E%8B)
- [07　材质、贴图与自动描边](https://github.com/chihya72/gakumas-modding/wiki/6-%E9%98%B6%E6%AE%B53-%E6%9D%90%E8%B4%A8%E4%B8%8E%E8%B4%B4%E5%9B%BE)
- [08　骨架与蒙皮映射](https://github.com/chihya72/gakumas-modding/wiki/7-%E9%98%B6%E6%AE%B54-%E9%AA%A8%E6%9E%B6%E4%B8%8E%E7%89%A9%E7%90%86)
- [09　检查、导出与安装](https://github.com/chihya72/gakumas-modding/wiki/8-%E9%98%B6%E6%AE%B55-%E6%A3%80%E6%9F%A5%E4%B8%8E%E5%AF%BC%E5%87%BA)

## 专题教程
- [10　发型与发饰](https://github.com/chihya72/gakumas-modding/wiki/9-%E5%8F%91%E5%9E%8B%E4%B8%8E%E5%8F%91%E9%A5%B0)
- [11　透明材质](https://github.com/chihya72/gakumas-modding/wiki/10-%E9%80%8F%E6%98%8E%E6%9D%90%E8%B4%A8)
- [12　外部模型与 A/T Pose 转换](https://github.com/chihya72/gakumas-modding/wiki/12-%E5%A4%96%E9%83%A8%E6%A8%A1%E5%9E%8B%E8%BD%AC%E6%8D%A2)
- [13　自建摇物与原版驱动器](https://github.com/chihya72/gakumas-modding/wiki/15-%E8%87%AA%E5%BB%BA%E6%91%87%E7%89%A9%E4%B8%8E%E5%8E%9F%E7%89%88%E9%A9%B1%E5%8A%A8%E5%99%A8)
- [14　原版物理读取与编辑](https://github.com/chihya72/gakumas-modding/wiki/16-%E5%8E%9F%E7%89%88%E7%89%A9%E7%90%86%E8%AF%BB%E5%8F%96%E4%B8%8E%E7%BC%96%E8%BE%91)
- [15　原生物理融合（实验性）](https://github.com/chihya72/gakumas-modding/wiki/13-%E5%8E%9F%E7%94%9F%E7%89%A9%E7%90%86%E5%BA%95%E6%A8%A1)

## 排错与维护
- [16　故障排查与日志](https://github.com/chihya72/gakumas-modding/wiki/11-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E4%B8%8E%E6%8E%92%E9%94%99)
- [17　旧工程迁移与版本兼容](https://github.com/chihya72/gakumas-modding/wiki/17-%E6%97%A7%E5%B7%A5%E7%A8%8B%E8%BF%81%E7%A7%BB%E4%B8%8E%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9)
- [18　高级操作与风险放行](https://github.com/chihya72/gakumas-modding/wiki/18-%E9%AB%98%E7%BA%A7%E6%93%8D%E4%BD%9C%E4%B8%8E%E9%A3%8E%E9%99%A9%E6%94%BE%E8%A1%8C)

## 制作图解

以下图片展示 RC4 制作端。游戏内菜单和日志以本手册的 RC5 说明为准。

[导入模型](https://raw.githubusercontent.com/wiki/chihya72/gakumas-modding/images/rc4-library.png) · [姿势转换](https://raw.githubusercontent.com/wiki/chihya72/gakumas-modding/images/rc4-pose.png) · [物理参数](https://raw.githubusercontent.com/wiki/chihya72/gakumas-modding/images/rc4-physics.png) · [组合底模](https://raw.githubusercontent.com/wiki/chihya72/gakumas-modding/images/rc4-panel.png) · [融合实例](https://raw.githubusercontent.com/wiki/chihya72/gakumas-modding/images/rc4-examples.png)
