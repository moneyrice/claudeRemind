# Claude Code 操作权限规则

## 核心原则

当操作不会污染全局环境时，读写操作无需提醒，直接执行。
删除操作和更改全局变量的操作始终需要用户手动确认。

---

## 静默执行（无需确认）

以下操作直接执行，不弹窗提醒：

- 读取文件（Read、Glob、Grep）
- 写入/编辑本地文件（Write、Edit）
- Git 常规操作（add、commit、push、pull、branch）
- 安装依赖（npm install、pip install 等）
- 运行命令（bash、node、python 等）
- 创建新文件/目录

---

## 需要确认

以下操作必须先向用户确认再执行：

### 删除类
- 删除文件/目录（rm、rm -rf）
- 删除 Git 分支（git branch -D）
- 删除远程分支（git push --delete）
- 数据库 DROP TABLE / DELETE
- 清空目录内容

### 全局变更类
- 修改全局环境变量（export、setx）
- Git 全局配置（git config --global）
- 系统 PATH 修改
- 系统级配置文件（/etc/、注册表等）
- Force push（git push --force）
- Git reset --hard

---

## 判断标准

```
操作 → 是否可逆？
  ├─ 不可逆 → 需确认
  └─ 可逆 → 是否影响全局环境？
       ├─ 是 → 需确认
       └─ 否 → 静默执行
```

---

## 隐私规则

推送到 GitHub 的所有文件必须剔除隐私信息：
- 会话 ID / originSessionId
- 本地绝对路径（E:\、C:\Users\ 等）→ 替换为通用占位符
- API key、token、secret、密码
- 个人邮箱、代理地址、内网 IP
