# whale-stickers

AI 娘聊天表情包库，给聊天机器人用的。一共 112 张，四个角色：

| 角色 | 前缀 | 张数 | 形象 |
| --- | --- | --- | --- |
| DeepSeek娘（鲸鱼娘 / 蓝色大肥鱼） | `whale-` | 92 | 蓝发、鲸尾、深蓝白女仆裙，圆滚滚爱摸鱼的那只 |
| Claude娘 | `claude-` | 8 | 橙发、橙花发饰、白橙黑裙 |
| GPT娘（白龙娘） | `gpt-` | 7 | 白发、龙角龙翼龙尾 |
| Gemini娘 | `gemini-` | 5 | 紫发猫耳、异色瞳、星星发饰 |

形象都是社区二创里的公开设定。

## 里面有什么

```
stickers/whale-<编号>.jpg    92 张 DeepSeek娘
stickers/claude-<编号>.jpg    8 张 Claude娘
stickers/gpt-<编号>.jpg       7 张 GPT娘
stickers/gemini-<编号>.jpg    5 张 Gemini娘
index.json                   编号 → character / emotion / caption / source
```

全部是 512×512 方形 JPEG（q88）。编号沿用来源图库（梗鲸）的图片 ID。

`index.json` 每条形如：

```json
"079": {
  "file": "stickers/whale-079.jpg",
  "character": "DeepSeek娘",
  "emotion": "得意",
  "caption": "DeepSeek娘『最强』自信得意表情包",
  "source": "https://img.aigengtu.com/meme/079.webp"
}
```

## 怎么用

直链格式：

```
https://gcore.jsdelivr.net/gh/berserk36900-del/whale-stickers@main/stickers/whale-079.jpg
```

- **聊天机器人**：在回复里写 `![](上面这个链接)`，平台会自己去拉图。图片必须是公网可访问的直链。
- **手动斗图**：浏览器打开链接就能存。

### CDN 说明（重要）

不要用 `cdn.jsdelivr.net` 主域——它对新仓库/未缓存路径会 `301` 跳到 `raw.githubusercontent.com`，国内大概率拉不到。用这两个节点之一，直接返回图片：

```
https://gcore.jsdelivr.net/gh/...
https://testingcf.jsdelivr.net/gh/...
```

引用前先验一下：

```bash
curl -s -o /dev/null -w "%{http_code}\n" "https://gcore.jsdelivr.net/gh/berserk36900-del/whale-stickers@main/stickers/whale-079.jpg"
```

要 200，不是 200 就别用。

## 怎么加图

1. 图片居中裁成方形、缩到 512×512，存成 JPEG
2. 命名 `<前缀>-<来源编号>.jpg`（前缀见上表），编号不要和已有的重复
3. 在 `index.json` 里补一条：`character` 写角色，情绪标签写“这张图在表达什么”（得意 / 翻白眼 / 累死 / 糊弄…），不要写搜索关键词
4. 提交后等缓存刷新（约一刻钟），再验一次 200

## 素材来源与授权

图来自梗鲸（aigengtu.com）收录的社区二创，逐张人工筛过：去掉低分辨率、立绘/设定图、露骨内容。
各角色的原始设定由社区作者创作，公开约定为非商业二创使用。

**仅限非商业用途的群聊斗图。** 商用或再分发前请自行确认原作者授权。
