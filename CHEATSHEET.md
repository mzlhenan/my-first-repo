# Git & GitHub 新手实战速查小抄

> 这是我在学习 GitHub 时整理的常用操作手册，随时翻看。

## 1. 自己写项目：每日存档上传 4 步曲

```bash
git status                    # 1. 先看看自己改了哪些文件
git add .                     # 2. 把改动装进“待打包区”
git commit -m "写了什么改动"   # 3. 本地拍快照（存档）
git push                      # 4. 上传到 GitHub 云端
```

## 2. 下载 & 更新别人开源的 AI 工具

```bash
# 下载（克隆）整个项目到本地
git clone https://github.com/作者/项目名.git

# 以后作者更新了，进入项目文件夹同步最新版
cd 项目名
git pull
```

## 3. 查看历史与“后悔药”

```bash
git log --oneline             # 查看所有历史存档记录
git diff                      # 查看具体改了哪几行代码
git restore 文件名             # 撤销某个还没存档的本地修改（恢复原样）
```

## 4. 拿到开源 AI 项目后的 30 秒体检清单

1. **先看 Releases**：有没有打包好的 `.exe` / 一键安装包？有的话直接下载用！
2. **再看 README.md**：直接找 `Quick Start` / `Installation` 章节。
3. **认准项目类型文件**：
   - `requirements.txt` / `pyproject.toml` → Python 项目
   - `package.json` → Node.js 项目
   - `docker-compose.yml` → Docker 一键部署项目
4. **看有没有 `.env.example`**：通常需要复制一份改名为 `.env` 并填入 API Key（切记不要把 `.env` 上传到公开仓库！）。
