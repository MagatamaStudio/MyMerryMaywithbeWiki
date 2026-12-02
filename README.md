# MyMerryMaywithbeWiki

KID《My Merry May》与《My Merry May be》的剧情资料站，日文原文 + 中文译文逐行对照。

## 数据概况

| 项目 | 数量 |
|---|---|
| 场景（脚本文件） | 414 |
| 文本行（= 对话框数） | 90,024 |
| 日文原文 | 90,024 行（完整） |
| 中文译文 | 39,817 行（44%） |

作品构成：

| 作品 | 章节 | 场景 | 日文行 | 中文行 |
|---|---|---|---|---|
| 《My Merry May》 | 7 | 146 | 32,344 | 8,738 |
| 《My Merry May be》 | 10 | 230 | 44,855 | 31,077 |
| 其他剧本 | 4 | 38 | 12,825 | 2 |

## 目录结构

```
docs/                      wiki 正文（Markdown）
├── index.md               首页
├── 关于本wiki.md          体例、已知问题、待办
├── 作品/                  两部作品与章节的归属
├── 章节/                  每章一页：场景表 + 译文完成度
├── 剧本/<章>/<场景>.md    414 个场景页，逐行中日对照
├── 角色/                  26 个角色页 + 其他角色
├── 用语/                  专有名词候选
└── 攻略/                  路线与结局骨架
site/                      构建好的静态站点（GitHub Pages 直接发布这个目录）
mkdocs.yml                 mkdocs 配置（含 nav）
```

## 本地预览

```bash
python -m http.server 8788
# 打开 http://127.0.0.1:8788/site/
```

也可以 `pip install mkdocs-material && mkdocs serve`，或直接用任意 Markdown 查看器打开 `docs/`。

## 部署

推送 `main` 后由 `.github/workflows/pages.yml` 把 `site/` 发布到 GitHub Pages。
首次需要在 Settings → Pages → Build and deployment → Source 选 **GitHub Actions**。

站点地址形如 `https://<用户名>.github.io/MyMerryMaywithbeWiki/`。

## 已知问题

- `Beginning/MC_A01.txt`（序章）的源文本编码损坏，日文不可读。
- 中文译文完成度 44%，缺译的场景页会标注。
- 角色页的说话人归类仍是初步结果，部分配角尚未并入正式条目。
