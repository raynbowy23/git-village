# git-village

用 Git 提交记录生成一座会动的像素风小镇，让它直接显示在 GitHub 个人主页 README 上。

## 项目介绍

**它是什么**：`git-village` 是一个 Rust 命令行工具与 GitHub Action。它读取某个账号的公开提交记录，把它们画成一座等距像素小镇：代码语言决定屋顶配色，历史累计提交数让城市一圈圈向外扩张，提交频率决定小镇的气氛与车流，最新的提交决定当天的活动场景。

**解决什么问题**：
- 让个人主页不再是一块空白，而是有生命力的动态形象，提交越多，小镇越大。
- 不需要额外维护图片，夜间工作流每天自动重绘并提交新的 GIF。
- 不依赖任何外部 API Key，只需 GitHub 官方 Token；私有提交始终不会被绘制。

**核心功能**：
- 城市模拟：六个成长阶段、四种日常心情、语言调色板、车流与塔吊运动。
- 七种环境（`historic`、`earth`、`sky`、`mars`、`futuristic`、`underwater`、`underground`），通过 `--setting` 或 Action 的 `setting` 输入切换。
- 导出 `village.gif`、`village.png` 与 `preview.html`，透明背景可适配 GitHub 明暗主题。
- 可直接复用的 composite Action，下载各版本发布的二进制并校验 SHA-256。

<p align="center">
  <img src="docs/village.gif" alt="作者的村庄，由 1,697 次公开提交绘制而成：中央广场周围环绕着一圈混合的城市街区">
</p>

```html
<img src="village/village.gif" alt="My commit village">
```

## 快速开始

按 [快速上手](docs/getting-started.md) 配置夜间工作流。composite Action 会下载每个版本发布的二进制；仓库自带的示例工作流则直接从源码安装。

```sh
cargo install --path .
git-village collect octocat --output snapshot.json
git-village render snapshot.json --output-dir village
```

采集数据需要已登录的 [GitHub CLI](https://cli.github.com/)。工具会输出 `village.gif`、`village.png` 和 `preview.html`。导出图片带透明背景和 4px 原生边距，可直接融入 GitHub 的浅色与深色主题。加上 `--background scene` 会画出完整天空、海洋与复古状态条，最低分辨率为 768 × 512。渲染器会自动降低帧间运动量，把 GIF 控制在 1 MB 以内；城市规模上限约为 600,000 次提交。

## 城市模拟
* 成长：全部公开提交记录会从中央广场开始，一块街区一块街区地向外扩张网格。

* 配色：建筑从活跃的编程语言取色，自然混合到各个街区。

* 运动：年度提交决定人口密度，月份提交决定车流量，周提交让塔吊持续作业。

* 状态条：场景视图带有复古 HUD，显示账号名、城镇阶段、提交总数、人口数量、当日心情与语言色块。

阈值与心情规则见 [设计文档](docs/design.md)。

用 `--setting` 或 Action 的 `setting` 输入选择外观。默认为 `historic`。下面这些静帧同样来自示例账号，使用 `--background scene` 渲染并裁掉了状态条。

## 环境设定

用 `--setting` 或 Action 的 `setting` 输入切换场景：

```sh
git-village render snapshot.json --output-dir village --setting mars
```

<table>
  <tr>
    <td align="center"><img src="docs/gallery/setting-historic.png" alt="Historic：暖色黄昏下的木屋建筑与田野"><br><code>historic</code></td>
    <td align="center"><img src="docs/gallery/setting-earth.png" alt="Earth：蓝色海面上的绿色草岛与帆船"><br><code>earth</code></td>
    <td align="center"><img src="docs/gallery/setting-sky.png" alt="Sky：漂浮在云海之上的岛屿"><br><code>sky</code></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/gallery/setting-mars.png" alt="Mars：红色星球上的岛屿、巨石与尘卷风"><br><code>mars</code></td>
    <td align="center"><img src="docs/gallery/setting-futuristic.png" alt="Futuristic：紫色天空下的霓虹网格与远景天际线"><br><code>futuristic</code></td>
    <td align="center"><img src="docs/gallery/setting-underwater.png" alt="Underwater：铺着海藻的沙底与射入的光束"><br><code>underwater</code></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/gallery/setting-underground.png" alt="Underground：布满紫色水晶与钟乳石的洞穴"><br><code>underground</code></td>
    <td></td>
    <td></td>
  </tr>
</table>

随着历史提交累计，小镇会依次经历六个成长阶段。

<table>
  <tr>
    <td align="center"><img src="docs/gallery/outpost.png" alt="Outpost：带帐篷的小灰岛"><br>前哨站，0 次提交</td>
    <td align="center"><img src="docs/gallery/hamlet.png" alt="Hamlet：几栋房屋的绿色小岛"><br>小村庄，100 次提交</td>
    <td align="center"><img src="docs/gallery/village.png" alt="Village：中央广场旁开始出现街区的圆形岛屿"><br>村庄，1,500 次提交</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/gallery/town.png" alt="Town：店铺与民房混杂的宽阔岛屿"><br>小镇，5,000 次提交</td>
    <td align="center"><img src="docs/gallery/city.png" alt="City：密集街区与中心的高楼"><br>城市，20,000 次提交</td>
    <td align="center"><img src="docs/gallery/metropolis.png" alt="Metropolis：拥有高耸市中心的大岛"><br>大都市，100,000 次提交</td>
  </tr>
</table>

最近的提交决定每天循环的心情。除下面四种外，其余日子都是「工作日」。

<table>
  <tr>
    <td align="center"><img src="docs/gallery/market-day.png" alt="Market day：广场上有摊位的晴朗城市"><br>赶集日，一周的首个提交日</td>
    <td align="center"><img src="docs/gallery/festival.png" alt="Festival：天空中有烟花的晴朗城市"><br>节庆，达到里程碑或繁忙的一周之后</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/gallery/night.png" alt="Night：月光下亮着窗户的夜色城市"><br>夜晚，连续 14 天安静之后</td>
    <td align="center"><img src="docs/gallery/abandoned.png" alt="Abandoned：阴天灰暗、毫无车流的城市"><br>荒废，连续 60 天安静之后</td>
  </tr>
</table>

## 开发
```sh
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo run --release --example generate-sheet -- target/review
```
评审生成器会输出各阶段 GIF 与效果对照图。核心 Rust 库按独立模块划分：数据采集、快照校验、发展规则、心情判定、环境素材、布局、深度光栅化、运动与图像编码，全部确定性执行。

## 致谢与许可

灵感来自 Anthony Yalong 的 [git-koi](https://github.com/yalongwastaken/git-koi)。改写过的代码与设计约定记录在 [NOTICE](NOTICE)。

基于 MIT 许可证发布，版权所有 Rei Tamaru，详见 [LICENSE](LICENSE)。
