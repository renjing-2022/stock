# Git 快速上手（本项目专用）

本文档面向本项目推送场景，覆盖从安装到推送到 GitHub 的完整流程。


## 一、Git 是什么

Git 是一个版本控制工具，用来：
- 记录代码每次修改（方便回滚）
- 多人协作不冲突
- 把代码同步到 GitHub 等远程仓库


## 二、安装与验证

### 1. 下载安装
官网：https://git-scm.com/download/win

安装时一路点 "Next" 即可（默认选项够用）。

### 2. 验证是否安装成功
打开 PowerShell 或 CMD，输入：

```bash
git --version
```

看到类似 `git version 2.43.0.windows.1` 即表示成功。


## 三、首次配置（只需做一次）

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"
```

这会在提交记录中显示你是谁。


## 四、核心命令速查

| 命令 | 作用 |
|------|------|
| `git init` | 在当前文件夹初始化 Git 仓库 |
| `git status` | 查看当前文件状态 |
| `git add .` | 把所有改动加入暂存区 |
| `git commit -m "描述"` | 提交改动，形成一次历史记录 |
| `git remote add origin 地址` | 关联远程仓库 |
| `git push -u origin main` | 推送到远程仓库 |
| `git pull origin main` | 从远程拉取最新代码 |
| `git log --oneline` | 查看提交历史（简洁版） |


## 五、本项目推送步骤

### 第 1 步：进入项目目录

```bash
cd "e:\培训\Class1\智能体Stock"
```

### 第 2 步：初始化仓库

```bash
git init
```

### 第 3 步：关联远程仓库

```bash
git remote add origin https://github.com/Bryce-come/Stock_Agent.git
```

> 如果提示 `fatal: remote origin already exists`，说明已关联过，跳过即可。

### 第 4 步：添加文件到暂存区

```bash
git add .
```

> `.gitignore` 会自动排除敏感文件（如 `.env`）和运行输出数据，无需担心误传。

### 第 5 步：提交

```bash
git commit -m "feat: 股票智能体 Agent 统一入口，支持 01-05 全链路"
```

### 第 6 步：推送

```bash
git branch -M main
git push -u origin main
```


## 六、常见问题

### Q1：推送时提示需要输入密码

GitHub 已停止支持密码登录，请使用 **Personal Access Token（PAT）**：

1. 登录 GitHub → 右上角头像 → Settings
2. 左侧最下方 Developer settings → Personal access tokens → Tokens (classic)
3. Generate new token (classic)
4. Note 填 "StockAgent"，Expiration 选 "No expiration"
5. 勾选 `repo` 权限
6. 点击 Generate token，**立即复制生成的字符串**

推送时：
- Username：你的 GitHub 用户名
- Password：粘贴刚才复制的 Token

### Q2：提示 `failed to push some refs`

远程仓库已有文件，与本地冲突。先拉取再推送：

```bash
git pull origin main --rebase
git push origin main
```

### Q3：想查看哪些文件会被提交

```bash
git status
```

绿色 = 已加入暂存区，红色 = 未加入，被忽略的文件不会显示。

### Q4：提交后发现漏了文件

```bash
git add 漏掉的文件
git commit --amend -m "feat: 股票智能体 Agent 统一入口，支持 01-05 全链路"
git push origin main --force-with-lease
```


## 七、.gitignore 说明

本项目已配置 `.gitignore`，以下文件不会被提交：

- `.env` —— 包含 Tushare Token 和 Azure OpenAI 密钥，**严禁上传**
- `__pycache__/` —— Python 缓存
- `a_share_out/*`、`market_analysis/*` —— 运行输出的数据与报告
- `lstm_models/`、`hybrid_predictions/` 等 —— 模型训练产物


## 八、日常更新代码（以后修改后推送）

```bash
cd "e:\培训\Class1\智能体Stock"
git add .
git commit -m "fix: 修复了某某问题"
git push origin main
```


## 九、更多学习资源

- 官方中文文档：https://git-scm.com/book/zh/v2
- 可视化练习：https://learngitbranching.js.org/?locale=zh_CN
