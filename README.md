# VeneraX 个人漫画源

这是按原配置包筛选的 VeneraX 订阅索引，收录 49 个源标识。
每个标识保留一条订阅记录。条目使用第三方仓库的公开脚本地址，
发布文件只需上传这里的 `index.json` 和 `README.md`。

## 发布与导入

1. 在自己的 GitHub 账号下创建仓库，例如 `venerax-sources`。
2. 将本压缩包内的两个文件上传到仓库的 `main` 分支根目录。
3. 在 VeneraX 打开「漫画源 → 漫画源仓库 → 添加仓库」，粘贴下列格式的地址并刷新。
4. 在列表里按需安装。已有同标识的源可以继续用原版本。

```text
https://raw.githubusercontent.com/<GitHub用户名>/venerax-sources/main/index.json
```

普通 GitHub Raw 地址需要客户端能够直接读取该索引。

## 收录规则与更新

同标识的源优先沿用已收录的实现。需要更换上游时，核对对应站点、脚本标识、版本及最低客户端要求。
部分链接固定到提交，其余脚本来自上游主分支。
更新此仓库时，先核对新的上游脚本，再一并修改条目的版本和 URL。
VeneraX 能从此文件查询源版本，文件本身需要仓库维护者刷新。

普通版本已覆盖的重制、多域或分流变体沿用对应基础条目，
部分日文、英文和多语言站点从本索引省去。
漫画家（热韩漫）、松子漫画、污漫天堂及需要登录、收藏或评论的拷贝漫画网页版，
可从原配置包或「VeneraX 精简补充源」单独安装。

如果 VeneraX 已安装同一标识的源，且现装版本运行正常，可以按需更新。

## 来源

- [Vensrc](https://github.com/laincat/vensrc)（8）
- [Handahao](https://github.com/handahao666-boop/venera_comic_source)（9）
- [zmf678](https://github.com/zmf678/venera-sources)（12）
- [LX7kM9](https://github.com/LX7kM9/venera-configs)（18）
- [Venera 官方](https://github.com/venera-app/venera-configs)（1）
- [meaninglesslyy](https://github.com/meaninglesslyy/venera-config)（1）

| 漫画源 | 标识 | 版本 | 索引来源 |
| --- | --- | --- | --- |
| 漫画柜 | `ManHuaGui` | 1.2.3 | Vensrc |
| 拷贝漫画 | `copy_manga` | 2.4.0 | LX7kM9 |
| Komiic | `Komiic` | 1.0.8 | Handahao |
| Mangabz | `mangabz` | 1.0.3 | LX7kM9 |
| 包子漫画 | `baozi` | 1.2.6 | LX7kM9 |
| GoDa漫画 | `goda` | 1.2.5 | LX7kM9 |
| 泰拉记事社 | `terrahistoricus` | 1.0.1 | Handahao |
| 动漫屋 | `dm5` | 7.0.3 | Vensrc |
| 漫画人 | `manhuaren` | 2.0.1 | LX7kM9 |
| 瓜子漫画 | `guazimanhua` | 1.0.4 | Handahao |
| CCC追漫台 | `ccc` | 1.0.9 | LX7kM9 |
| 百合会 | `baihehui` | 1.0.2 | LX7kM9 |
| 嗶哩漫畫 | `bilimanga` | 1.2.7 | Handahao |
| comick | `comick` | 1.3.0 | Vensrc |
| 丁漫画 | `dingmanhua` | 1.8.2 | LX7kM9 |
| 动漫啦 | `dongman_la` | 1.0.6 | LX7kM9 |
| 飞翔漫画 | `ffppt` | 1.1.1 | LX7kM9 |
| 古风漫画 | `GfmhApp` | 1.3.0 | Handahao |
| 热辣漫画 | `hot_manga` | 1.0.0 | zmf678 |
| 爱看漫 | `ikmmh` | 3.0.2 | LX7kM9 |
| 来漫画（分流） | `laimanhua_split` | 1.2.2 | LX7kM9 |
| 51漫画 | `manga51` | 1.3.0 | LX7kM9 |
| MangaDex | `manga_dex` | 1.2.0 | Venera 官方 |
| 香蕉漫画 | `manhuauo_banana_v2` | 1.0.3 | Handahao |
| 漫蛙吧 | `manwaba` | 1.1.3 | Handahao |
| 漫网 | `manwang` | 1.3.4 | LX7kM9 |
| 漫画1234 | `mh1234` | 1.4.3 | zmf678 |
| 漫小肆 | `mxs` | 1.0.0 | zmf678 |
| MYCOMIC | `mycomic` | 1.2.0 | Vensrc |
| 如漫画 | `rumanhua` | 2.4.2 | LX7kM9 |
| W漫画 | `wmanhua` | 1.0.4 | LX7kM9 |
| 优酷漫画 (修复版) | `ykmh` | 1.0.7 | Handahao |
| 再漫画 | `zaimanhua` | 1.3.4 | LX7kM9 |
| zero搬运网 | `zerobyw33` | 1.2.0 | Handahao |
| 禁漫天堂 | `jm` | 1.9.4 | Vensrc |
| Picacg | `picacg` | 1.0.6 | zmf678 |
| ehentai | `ehentai` | 1.2.1 | zmf678 |
| nhentai | `nhentai` | 1.1.2 | Vensrc |
| hitomi.la | `hitomi` | 1.1.2 | zmf678 |
| H-Comic | `hcomic` | 1.0.0 | zmf678 |
| 紳士漫畫 | `wnacg` | 1.0.7 | meaninglesslyy |
| jcomic.net | `jcomic` | 1.0.0 | zmf678 |
| A漫 | `aman8` | 1.0.0 | zmf678 |
| 18漫画 | `mh18` | 1.0.0 | zmf678 |
| CosplayTele | `cosplaytele` | 1.7.0 | Vensrc |
| 4KHD | `fourkhd` | 2.0.7 | Vensrc |
| Kavita | `kavita` | 1.0.0 | zmf678 |
| Komga | `komga` | 1.0.0 | zmf678 |
| Lanraragi | `lanraragi` | 1.3.1 | LX7kM9 |
