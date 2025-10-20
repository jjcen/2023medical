# 2023medical-main

仓库已完成 Git 初始化，并添加了基础的 `.gitignore`。

## 快速开始
- 查看状态：`git status`
- 首次暂存：`git add -A`
- 首次提交（可选）：`git commit -m "chore: initial repository setup"`

## 说明
- 默认分支：`main`
- 忽略规则：已覆盖 Python/虚拟环境/Django 常见文件（如 `__pycache__/`、`.venv/`、`*.sqlite3` 等）。
- 如果需要排除静态与媒体文件，可在 `.gitignore` 中取消注释 `staticfiles/`、`media/`。

## 后续建议
- 如有依赖文件，建议添加 `requirements.txt`。
- 如为 Django 项目，可在项目根目录放置 `manage.py` 并配置好 `settings.py` 后再运行：`python manage.py runserver`。