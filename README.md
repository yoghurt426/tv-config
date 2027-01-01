# 影视仓单仓配置测试版

`config.json` 是独立重写的单仓配置，供项目内的影视仓 TV 6.2.10（32 位 ARM）安装包测试。它使用 7 个标准 JSON 点播接口，不引用原「盒子迷」单仓或其 Spider JAR。`from/...` 限定各站点返回 M3U8 线路。

项目文件夹现也保留用户提供的 `影视仓-TV6.2.19-32位-armv7.apk`。安装包内部声明 `versionName=6.2.19`、`versionCode=205`，与旧版 6.2.10 使用相同包名 `com.huawei.himovceie` 和相同的 `META-INF` 签名证书，包含 `armeabi-v7a` 原生库；最低 Android API 从旧版的 24 变为 23。ZIP 完整性检查通过。新版 SHA-256：`F83AC1FED586C26F3A1242EE30E16E48D6C294D30EB42C7E9FB5EE9FFF9C105A`。用户称它是前一天更新的最新版本；发布来源和日期未能独立核实，也尚未在电视上测试前述配置问题。

## 电视填写的公网地址

`https://yoghurt426.github.io/tv-config/config.json`

这是 GitHub Pages 发布的固定地址。仓库：[yoghurt426/tv-config](https://github.com/yoghurt426/tv-config)。以后在仓库的 `main` 分支更新 `config.json`，同一个网址会随 Pages 重新部署而更新；电脑关机不影响访问。首次发布和后续更新可能需要等待部署完成。

之前的测试地址 `https://tv-config-7f49a2.independentbraid1024.chatgpt.site/config.json` 仍是旧版本快照，更新 GitHub 仓库不会自动同步它。

## 搜索结果诊断

电视截图显示的是搜索结果页：标题为「搜索(2/7)」，左侧出现红牛和厂长，**不能据此判断只有两个站点导入配置**。正式配置共有 7 个站点，其中如意、红牛、厂长开启搜索，其余 4 个关闭搜索。电脑端用截图中的「欢迎来龙餐馆」检索，非凡、如意、红牛、厂长返回了结果；电视端仅出现两家，可能与电视访问或客户端搜索行为有关，原因尚未确认。

`config-source-test.json` 保留 7 个接口，增加浏览器 User-Agent，并临时把所有站点设为可搜索、关闭快速搜索，明确设置 `hide: 0`。用户在 6.2.19 上导入后，搜索页仍只显示红牛和厂长的结果。这说明这些试验设置未解决当前搜索问题；它不能证明其余站点没有导入，也不能保证所有站点都能搜索或播放。日常使用应切回正式配置。

诊断地址：`https://yoghurt426.github.io/tv-config/config-source-test.json`

下一步单源诊断：`https://yoghurt426.github.io/tv-config/config-search-ry-test.json` 只包含如意一个点播站点，开启搜索并设置浏览器 User-Agent，不包含网盘插件。用于在电视端搜索「西游记」：若有结果，则如意接口本身至少可在电视端被搜索，应继续排查聚合搜索；若无结果，则应检查电视访问或影视仓与如意接口的兼容性。电脑端同一接口以该片名可返回搜索结果。测试后切回正式配置。

## 首页标签试验

用户提供的另一配置截图在「主页」后有「热播电影、热播剧集、筛选、榜单」等标签。原「盒子迷」配置的第一个站点是 `csp_Douban`，其 Spider JAR 中包含这些标签文本；当前独立配置没有该插件，故不能仅通过重命名 CMS 站点得到相同页面。

试验地址：`https://yoghurt426.github.io/tv-config/config-home-tabs-test.json`。它在正式配置的 7 个站点前添加一个 `csp_Douban` 首页入口，暂时引用用户原配置的 Spider JAR，已确认该地址返回的文件与原配置声明的 MD5 `afdc4c6a9d641217e6f832abed9fbc3f` 一致。用户已确认电视上出现首页标签；标签内的数据是否可用仍待测试。**此试验版依赖原配置的第三方插件，不属于完全独立方案；正式配置没有改动。**

## 百度与夸克网盘试验版

首次试验地址：`https://yoghurt426.github.io/tv-config/config-pan-test.json`。用户反馈在电视上导入后持续转圈，暂不使用。

诊断版地址：`https://yoghurt426.github.io/tv-config/config-pan-retry.json`。诊断版将插件地址放在三个网盘入口各自的 `jar` 字段，不在顶层配置使用 `spider`；插件改从原作者的 GitHub Pages 获取。两种地址在电脑端下载内容的 MD5 相同。用户反馈这份诊断版在电视上仍无法进入首页，故暂不使用。插件是否不兼容、访问失败或另有原因尚未确定。

进一步试验地址：`https://yoghurt426.github.io/tv-config/config-home-pan-test.json`。它以**已能显示首页标签的原配置 JAR**为基础，保留 `csp_Douban` 和 7 个点播站点，新增 `csp_Config`、`csp_PanQuark`、`csp_PanBaidu` 三个入口。该 JAR 在电视上至少能加载首页，但网盘入口、二维码登录和播放仍未验证；也不能保证导入时不转圈。与正式配置分开测试。

这份配置保留原有 7 个点播站点，另外添加「网盘登录与设置」「我的夸克网盘」「我的百度网盘」三个入口。**正式地址 `config.json` 没有改变。** 这三个入口用于浏览和播放自己网盘账号中的文件；它们不是百度、夸克分享资源的全网搜索接口。

前两版试验依赖[第三方网盘插件](https://github.com/larry-biu/tvbox-config/blob/7ae6a5fc972dd09055b71166ab56ae19170e54c7/assets/luban-ea4b41508b55c6bb.jar)，以固定提交和 MD5 `29a9f36b2e4d386a5849aaf80d56662d` 引用。进一步试验依赖用户原配置的第三方 JAR。两份 JAR 均已静态确认包含 `csp_Config`、`csp_PanQuark`、`csp_PanBaidu` 类；二维码登录和播放尚未在这台电视上验证，也无法仅凭静态检查保证插件如何处理登录凭证。公开配置文件不含任何账号、Cookie 或令牌。请先用不存重要文件的测试账号扫码；如果你不信任该插件，不要扫码授权。

电视测试：先记下正式配置地址，然后临时切换到诊断版地址并刷新配置。先确认能否进入首页、是否能看到原有站点；再打开「网盘登录与设置」寻找夸克、百度扫码入口，然后检查对应的「我的网盘」。若任一步失败，切回正式地址，并记录卡在哪一步和屏幕提示。网盘会员、限速、文件格式和接口改动也可能影响播放。

## 长期维护

在 GitHub 仓库打开 `config.json`，点铅笔图标编辑，修改后点 **Commit changes** 提交到 `main` 分支。建议每次只增删少量接口，先确认其目录、详情、搜索和播放清单，再到电视上实测。接口失效时可以先移除对应的 `sites` 项，避免影响日常使用。不要把 APK、私人账号、访问令牌或密码上传到公开仓库。

## 已完成的检查

- 配置文件符合 JSON 语法，7 个站点的 `key` 不重复。
- 制作时从当前电脑网络访问 7 个接口，均能返回目录和样本影片详情。
- 各接口的样本影片均返回了 M3U8 线路，抽查的播放清单均返回 `#EXTM3U`。
- 如意、红牛、厂长的搜索请求返回了匹配结果。非凡、樱花、无尽的搜索请求返回 403，索尼返回「暂不支持搜索」；后四个站点关闭了搜索开关，仍可尝试从目录浏览。

这些检查仅覆盖各站点的一个样本。电视端能否导入、每部影片能否播放、电视网络能否访问相同域名，还需要实测。第三方接口和播放地址可能变化。

## 在电视上试用

1. 先在影视仓里记下目前的配置地址，以便随时切回。
2. 在影视仓「设置 → 配置地址」填入上面的公网地址并加载。电脑上的 `C:\...` 文件路径不能直接填进电视。若应用支持本地文件导入，也可以尝试导入 `config.json`。
3. 先测试能否显示 7 个站点，再逐站检查目录、搜索和播放。

若公网地址暂时无法从电视访问，也可在本文件夹打开 PowerShell，运行 `python .\serve_config.py`，在电视中填入 `http://<电脑局域网IP>:8765/config.json`。这个小服务只提供 `config.json`，不会共享项目文件夹里的 APK 和其他文件。电脑和电视需要处于同一局域网，电脑要保持开机且服务正在运行。

## 格式与接口参考

- [TVBoxOS 配置结构](https://github.com/q215613905/TVBoxOS)
- [苹果 CMS Provide 接口参数说明](https://docs.mac-cms.com/cms/cms-api)
- [公开 TVBox 配置示例](https://github.com/jiusanzhou/tvbox/blob/main/tvbox.json)
- [索尼资源接口说明](https://suonizy.net/help/)
- [厂长资源接口说明](https://changzhang.tv/help/maccms8)
- [无尽资源配置示例](https://github.com/tushen6/Tomorrow/blob/master/caiji.json)
