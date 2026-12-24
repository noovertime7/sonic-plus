# Sonic Plus 二次开发仓库

当前仓库以 `https://github.com/noovertime7/sonic-plus.git` 为远端，基于 Sonic 代码整理为单仓库。

## 目录结构

- `sonic/`：博客核心、管理 API、内置管理后台和默认主题。
- `sonic/resources/template/theme/default-theme-anatole/`：Anatole 主题源码，也是当前运行时使用的主题目录。
- `console/`：上游 Halo Admin 参考代码，不纳入 Sonic 的运行链路。
- `.upstream-git/`：本地保留的上游 Git 元数据，不会提交到本仓库。

## 当前运行链路

```text
浏览器 -> sonic/:8080
       ├─ /              主题渲染的博客页面
       └─ /admin         Sonic 内置管理后台
          /api/admin     Sonic 管理 API
```

## 本地启动

```bash
cd all/sonic
GOPROXY=https://proxy.golang.org,direct go run . -config conf/config.yaml
```

首次打开 `http://localhost:8080/admin#install` 完成初始化。开发时请复制一份配置文件，不要把生产数据库密码提交到 Git。

## 主题开发

```bash
cd all/sonic/resources/template/theme/default-theme-anatole
pnpm install
pnpm build
```

Sonic 已经自带管理后台，页面资源在 `sonic/resources/admin/`，管理接口在 `sonic/handler/admin/`。不要直接把 `console/` 构建产物覆盖到这里，因为 `console/` 面向 Halo API，和 Sonic API 不兼容。
