# NextChat 静态版 · 虚拟主机部署包

| 项目 | 内容 |
| --- | --- |
| 上游项目 | https://github.com/ChatGPTNextWeb/NextChat |
| 版本 | v2.16.1（commit `1d3dc33`） |
| 构建模式 | `BUILD_MODE=export`（Next.js 静态导出，Hash 路由） |
| 运行环境 | 纯静态，任何虚拟主机 / 对象存储 / GitHub Pages 均可 |
| **部署位置** | **网站根目录**（`public_html/` 直下），访问 `https://你的域名/` |
| **Key 策略** | **不写死任何 Key**，由每个用户在「设置」里填写，存浏览器 localStorage |

## 本版定制（相对上游默认）

| 项目 | 默认值 | 说明 |
| --- | --- | --- |
| 用户头像 | `/avatar-user.png`（你提供的图） | 已内置于包内，用户与 AI 对话时显示 |
| 界面语言 | 简体中文 | 不跟随浏览器语言；用户仍可在「设置 → 语言」切换 |
| 页面 `lang` | `zh-CN` | 利于浏览器翻译/朗读识别 |

- 想换头像：直接替换包里的 `avatar-user.png`（建议 256×256 方图），或让用户在设置里点「头像」换成 emoji。
- 想换回自动识别语言：改 `app/locales/index.ts` 的 `getLanguage()` 后重新构建。

## 一、包内文件

```
nextchat-static/
├── index.html            ┐
├── 404.html              │
├── _next/                ├── 上传到网站根目录的全部静态文件
├── avatar-user.png       ├── 默认用户头像
├── masks.json 等         │
├── proxy.php             ├── 可选：PHP 中转（解决跨域 / 被墙）
├── .htaccess             ├── 可选：Apache 虚拟主机用（透传 Authorization 头）
└── README.md
```

## 二、部署（3 步）

1. 把本目录**除 README.md 外**的所有文件上传到网站根目录（或子目录）。
2. 浏览器打开 `https://你的域名/`。
3. 点左下角 **设置**，在「接口设置」里：
   - 服务商选择 `OpenAI` / `DeepSeek` / `Alibaba` / `ChatGLM` / `Moonshot` / `Anthropic` …
   - **API Key 填自己的**
   - 接口地址一般保持默认即可

配置只存在当前浏览器，换设备/清缓存需重填。Hash 路由（`/#/chat`），**不需要伪静态规则**，刷新不会 404。

## 三、必须知道的两件事

### 1. 接口地址填「域名根」，不要带 `/v1`

NextChat 会自动在后面拼接 `/v1/chat/completions`、`/v1/models` 等路径：

| 正确 | 错误（会变成 /v1/v1/...） |
| --- | --- |
| `https://api.openai.com` | `https://api.openai.com/v1` |
| `https://你的域名/proxy.php/openai` | `https://你的域名/proxy.php/openai/v1` |
| `https://api.deepseek.com` | `https://api.deepseek.com/v1` |

### 2. 跨域（CORS）——什么时候需要 proxy.php

静态版由**用户浏览器直接请求服务商**，因此：

| 服务商 | 浏览器直连 | 说明 |
| --- | --- | --- |
| DeepSeek / Moonshot / 通义千问 / 智谱 / 硅基流动 / 302.AI | ✅ 一般可用 | 服务商允许跨域，直接用 |
| OpenAI 官方 `api.openai.com` | ❌ 被 CORS 拦截 | 需要中转 |
| Anthropic 官方 | ❌ 需要中转 | 同上 |
| Google Gemini | ⚠️ 视情况 | 建议走中转 |

若控制台报 `blocked by CORS policy`，把 `proxy.php` 传到主机根目录，
再把「接口地址」改成：

```
https://你的域名/proxy.php/openai
```

主机不支持 PATH_INFO 时改用：

```
https://你的域名/proxy.php?u=openai
```

其他服务商把 `openai` 换成 `anthropic`、`google`、`deepseek`、`qwen`、`glm`、
`moonshot`、`siliconflow`、`xai`、`openrouter` 等（完整白名单见 `proxy.php` 顶部）。

> `proxy.php` 只做转发：Key 由前端用户填写，脚本原样透传 `Authorization`，**不保存、不写死**。
> 若虚拟主机是 Apache + FastCGI，请一并上传 `.htaccess`，否则 Authorization 头可能被吞掉。

## 四、安全提示

- 静态版**没有服务端访问码**，任何拿到网址的人都能打开页面（但用不了你的 Key，包里根本没有 Key）。
- `proxy.php` 对公网开放时，任何人都能借你的域名做中转（不花你的额度，但耗你的流量）。
  建议在主机面板限制来源，或给目录加 Basic Auth。
- 若要「只给特定人用」，请在主机控制面板给目录设置密码，这是虚拟主机最简单的权限方案。

## 五、常见问题

**打开空白 / 404**
确认 `_next/` 目录完整上传（约 8.6 MB、94 个文件），`index.html` 在根目录。

**样式丢失 / 白屏（放错目录）**
本包资源路径为绝对路径 `/_next/...`，**只能放在域名根目录**。放到 `/nextchat` 这类
子目录会全部 404，必须用 `NEXT_PUBLIC_BASE_PATH=/nextchat yarn export` 重新构建。

**没有「访问码」输入框**
静态导出模式不启用服务端访问码，属正常。

**MCP / 实时语音 / WebDAV 同步不可用**
这些功能依赖 Node.js 服务端。静态版已内置空实现，MCP 入口自动隐藏，不影响对话。

**字体/图标加载慢**
构建里引用了 Google Fonts，国内可能加载失败，不影响使用（会回退系统字体）。

## 六、重新构建（二次修改）

```bash
git clone https://github.com/ChatGPTNextWeb/NextChat.git
cd NextChat
yarn install
yarn export          # BUILD_MODE=export BUILD_APP=1 next build
# 产物在 out/
```

本包相对上游做了 9 处改动：

1. `app/mcp/actions.ts` → 替换为浏览器端空实现（原文件是 `"use server"` 模块，
   静态导出不支持 Server Actions，会直接构建失败）。原文件备份在 `actions.ts.bak`。
2. `next.config.mjs` → 增加 `eslint.ignoreDuringBuilds: true`（新版 eslint 插件在构建时崩溃）。
3. 导出后删除 `index.html` / `404.html` 里被 Next 误生成为 `<script>` 的 CSS 引用
   （会在控制台抛 `Unexpected token '.'`）。
4. 用户头像改为内置图片 `/avatar-user.png`：`app/components/emoji.tsx` 的 `EmojiAvatar`
   支持 `http(s)://`、`data:image/`、`/` 开头的值渲染成 `<img>`，其余仍按 emoji 处理。
5. 界面默认简体中文：`app/locales/index.ts` 里 `DEFAULT_LANG = "cn"`，
   并**移除按浏览器语言探测**的逻辑（否则 en-US 浏览器仍会显示英文）；
   `app/layout.tsx` 的 `<html lang>` 改为 `zh-CN`。
6. 显式声明 favicon / apple-touch-icon，否则浏览器会去站点根请求 `/favicon.ico` 而 404。
7. 插件市场三个 schema 本地化：上游指向的 `ghp.ci` 代理已失效（DNS 不解析），
   改为随包内置 `plugins/*/openapi.json`，不再依赖外部 CDN；并保留
   jsDelivr → GitHub raw 的镜像回退。
8. 关闭上游内置的 Google Analytics（`DEFAULT_GA_ID`），否则访客数据会报到项目作者的统计账号。
   需要统计时构建时设 `GA_ID` 环境变量。
9. 生产构建静音 `skip setItem` / `localStorage is not available` 这类无害但刷屏的告警。

**换部署目录必须先改构建设置**：资源路径是绝对路径 `/_next/...`，
本包只能部署在域名根目录；要放到 `/nextchat` 等子目录，必须
`NEXT_PUBLIC_BASE_PATH=/nextchat yarn export` 重新构建（源码已支持该变量）。
