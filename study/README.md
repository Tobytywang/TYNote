# study — 学习代码归档

本目录收纳与博客无关、但值得长期留存的**学习练手代码**。原属独立仓库 `TYStudy`，于 2026-12-02 并入 TYNote。

归档原则：**只留可版本化的源码与工程定义文件，构建产物一律不留**（可再生成的中间件不占仓库体积，也不进 Git 历史）。

---

## 子项目导航

| 目录 | 内容 | 技术栈 | 可运行性 |
|------|------|--------|----------|
| [study_msc](#studymsc) | 8051 单片机 8 个递进式例程 | C51 / Keil μVision | 需 Keil + AT89C52 硬件或仿真 |
| [study-composer](#study-composer) | Composer 自动加载 + Macaw 路由 | PHP / Composer | 需 PHP CLI + `composer install` |
| [study-jquery](#study-jquery) | jQuery 选择器交互演示 | jQuery 3.2.1 | 浏览器直接打开 |
| [study-ajax](#study-ajax) | 占位目录，暂无内容 | — | — |

---

## study_msc

Keil μVision C51 工程，目标器件 **AT89C52**（24MHz），工程文件 `test.uvproj`，启动代码 `STARTUP.A51`。

八个例程按外设难度递进，每个 `mainN.c` 独立编译烧录：

| 文件 | 内容 | 关键点 |
|------|------|--------|
| `main.c` | 点亮单个 LED | `sbit` 位定义，`P1^0` 输出低电平 |
| `main2.c` | 8 个 LED 依次流水 | 软件延时 `delay()`，`#define on 0 / off 1` 极性抽象 |
| `main3.c` | 循环移位流水灯 | `<intrins.h>` 的 `_crol_()` 循环左移 |
| `main4.c` | 移位流水 + 蜂鸣器 | `P2^3` 驱动蜂鸣器与 LED 同步 |
| `main5.c` | 数码管静态显示 | 段选 `P0` / 位选 `P2^4~P2^7` 分离 |
| `main6.c` | 数码管段码表 | `uchar code sz[17]` 共阴段码表 + 位选切换 |
| `main7.c` | 按键直通 LED | `P3^4~P3^7` 读键值直接映射到 LED |
| `main8.c` | 按键消抖 + 状态翻转 | 10ms 延时二次确认，`~led1` 翻转 |

> `main7.c` 中 LED 引脚交替定义在 `P1` 与 `P2`（`led2 = P2^1`、`led4 = P2^3`…），与 `main2.c` 的全 `P1` 接法不同 —— 这是换板后的接线差异，不是笔误。

**未归档**：`Objects/`、`Listings/`、`test.uvopt`、`test.uvgui.*`（编译产物与 GUI 布局）。`test.uvopt` 缺失时 Keil 会自动重建默认配置。

---

## study-composer

PHP 的 Composer 入门 demo：验证 PSR-4 自动加载与 Macaw 路由库。

```bash
cd study-composer
composer install          # 重建 vendor/
cd public && php -S 127.0.0.1:8000
```

| 文件 | 作用 |
|------|------|
| `composer.json` | 唯一依赖 `noahbuscher/macaw: dev-master` |
| `composer.lock` | 锁定版本，保证复现 |
| `public/index.php` | 入口：加载 `vendor/autoload.php` → 引入路由表 |
| `config/routs.php` | 三条路由：`/` → Hello World，`fuck` → 成功，`(:all)` → 未匹配兜底 |

**未归档**：`vendor/`（`composer install` 可重建，且已被 `.gitignore` 的 `vendor` 规则覆盖）。

---

## study-jquery

jQuery 选择器交互演示，单页 HTML，左侧为被操作的 DOM 结构，右侧为「基本 / 层级 / 基本筛选」三组按钮，点击后高亮匹配元素并在左下角显示命中数量。

```
study-jquery/jquery/选择器/index.html   # 直接双击用浏览器打开
```

覆盖选择器：`*`、`.class`、`element`、`#id`、`>`、后代、`+`、`~`、`:eq()/:gt()/:lt()`、`:even/:odd`、`:first/:last`、`:header`、`:lang()`、`:not()`、`:root`、`:target`。

> jQuery 走 CDN（`code.jquery.com`），离线环境需先本地化脚本。

---

## study-ajax

空占位目录，仅有 README 占位，无实际内容。保留以免将来补写时重建目录。
