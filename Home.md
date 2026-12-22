# GakumasMI 作者手册 · RC4

适用于 Windows x64、Blender 4.2 / 4.5、插件 1.10.0 RC4 和 Runtime 1.3.0 RC4。**本页对应 2026-12-23 更新的 RC4 测试包，尚未正式发布。** 九月旧版用户先看 [工程迁移](https://github.com/chihya72/gakumas-modding/wiki/17-%E6%97%A7%E5%B7%A5%E7%A8%8B%E8%BF%81%E7%A7%BB%E4%B8%8E%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9)。

**只想使用别人制作的 MOD**，看 [安装运行时](https://github.com/chihya72/gakumas-modding/wiki/1-%E5%AE%89%E8%A3%85%E4%B8%8E%E8%B5%84%E6%BA%90) 和 [放置成品](https://github.com/chihya72/gakumas-modding/wiki/8-%E9%98%B6%E6%AE%B55-%E6%A3%80%E6%9F%A5%E4%B8%8E%E5%AF%BC%E5%87%BA)。无需 Blender 或 Unity。

**第一次制作**，准备一件有 UV、材质、骨架和权重的衣服，先走 01–04 做普通不透明版本。确认游戏中模型方向、动作和颜色正常，再逐项加薄纱和物理。

**从已有工程继续**，直接查 05–09。想给宽袖增加物理，先读 13–14 区分自建链和参考参数，再看 15 的双振袖和手动刷权重示例。

## 本次更新

- **首次制作也能离线完成。** 指定 libraries 后，[按名称选择模型并导入参照](https://github.com/chihya72/gakumas-modding/wiki/14-%E6%8A%93%E5%B8%A7%E4%B8%8E%E6%A8%A1%E5%9E%8B%E6%9F%A5%E6%89%BE)，无需抓帧或安装游戏。实机验证时再用 Runtime。
- **换装后皮肤发黑。** 保留原 MOD 和 t4 设置，退出游戏并更新 Runtime。参见[复测与日志](https://github.com/chihya72/gakumas-modding/wiki/11-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E4%B8%8E%E6%8E%92%E9%94%99)。
- **物理融合仍为实验性功能。** 普通制作保持关闭。旧测试包可能显示相同的版本号，请按本次包内说明更新。

## PNG 快速指南

[安装与导出](https://raw.githubusercontent.com/wiki/chihya72/gakumas-modding/images/rc4-install.png) · [直接导入模型](https://raw.githubusercontent.com/wiki/chihya72/gakumas-modding/images/rc4-library.png) · [物理融合面板](https://raw.githubusercontent.com/wiki/chihya72/gakumas-modding/images/rc4-panel.png) · [融合实例](https://raw.githubusercontent.com/wiki/chihya72/gakumas-modding/images/rc4-examples.png) · [肤色复测与日志](https://raw.githubusercontent.com/wiki/chihya72/gakumas-modding/images/rc4-ramp.png)

## 新手入门
- [01　安装插件与 Runtime](https://github.com/chihya72/gakumas-modding/wiki/1-%E5%AE%89%E8%A3%85%E4%B8%8E%E8%B5%84%E6%BA%90)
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
- [16　常见问题与日志](https://github.com/chihya72/gakumas-modding/wiki/11-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E4%B8%8E%E6%8E%92%E9%94%99)
- [17　旧工程迁移与版本兼容](https://github.com/chihya72/gakumas-modding/wiki/17-%E6%97%A7%E5%B7%A5%E7%A8%8B%E8%BF%81%E7%A7%BB%E4%B8%8E%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9)
- [18　高级操作与风险放行](https://github.com/chihya72/gakumas-modding/wiki/18-%E9%AB%98%E7%BA%A7%E6%93%8D%E4%BD%9C%E4%B8%8E%E9%A3%8E%E9%99%A9%E6%94%BE%E8%A1%8C)

页面沿用旧文件名以保留书签。目录中的序号表示阅读顺序。图中控件由 Blender 4.5 实际绘制，为便于阅读在独立区域展开，使用时从 3D 视图按 N 打开 GakumasMI。示例路径和资源数量以自己的安装为准。

本工具只用于本地视觉修改。更换模型前保存工程，保留原始网格和可回退的成品。
