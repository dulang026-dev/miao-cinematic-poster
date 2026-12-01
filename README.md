# 苗服电影海报 Skill

`miao-cinematic-poster` 是一个用于 Codex 的生图 Skill。给它一个主题，就能生成写实的竖版角色海报。也可以给一张现有海报和新的参考图，指定只改姿势、人物站位、光线或场景。

## 能做什么

- 根据主题设计人物动作、构图、电影光照和服装质感，默认输出一张 2:3 竖版海报。
- 在续改时区分底稿、姿势参考与光照参考。按需求核对手脚的支撑点、人物朝向和光线落点。
- 从画面的物象、光线或人物关系提炼四字中文标题，默认在左上角竖排。也可以指定标题、语言、画幅或服装。

## 怎么用

1. [下载 ZIP](https://github.com/dulang026-dev/miao-cinematic-poster/archive/refs/heads/main.zip) 并解压，将包含 [SKILL.md](SKILL.md) 的目录保存为 `miao-cinematic-poster`。
2. 个人使用时，把目录放进 `~/.agents/skills/`。只在某个项目使用时，放进项目的 `.agents/skills/`。使用具备图像生成能力的 Codex 会话。
3. 在 Codex 中输入 Skill 名和主题，例如：

   ```text
   $miao-cinematic-poster 雨夜渡口
   ```

4. 继续改图时可以在同一对话中上传参考，再写清要改的部分。例如「沿用这张海报的人物和服装，用新参考图的低机位和撑地姿势」。只给主题时，Skill 会补全场景和题名。

## 效果示例

| 《银衣听雾》 | 《金照红妆》 |
| --- | --- |
| <img src="examples/silver-in-the-mist.jpg" width="280" alt="银衣听雾：冷雾中的银饰苗服男子"> | <img src="examples/golden-light-bridal-red.jpg" width="280" alt="金照红妆：暖日照进苗寨，红衣女子与跪地男子相对"> |
| 冷雾单人海报。靛蓝刺绣、银饰、单膝姿态与左上四字题名。 | 苗寨婚礼场景。暖金逆光落在男子头肩，红嫁衣女子与他相对，苗寨、瀑布和亲人交代场景。 |

以上两张均为制作与迭代过程中生成的海报。完整规则见 [SKILL.md](SKILL.md)。
