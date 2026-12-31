# c-catmanager[README.md](https://github.com/user-attachments/files/37040991/README.md)
# 校园流浪猫档案与领养管理系统

> C 语言期末课程设计 · 单链表 + 文件持久化 + 控制台菜单

## 1. 题目与场景

**题目：** 校园流浪猫档案与领养管理系统

**场景：** 校园里的流浪猫缺少统一档案，绝育、健康、投喂和领养信息容易散落。本系统给每只猫建立一条档案记录，用单链表组织全部档案，支持文件加载/保存、增删改查、排序、统计、投喂和领养匹配。

## 2. 功能菜单

```
========== 校园流浪猫档案与领养管理系统 ==========
  1. 从文件加载档案        2. 保存档案
  3. 新增猫咪              4. 删除档案
  5. 修改档案              6. 查询猫咪
  7. 排序浏览              8. 数据统计
  9. 投喂互动             10. 过一天
 11. 领养匹配              0. 退出
==================================================
```

**取消输入：** 在任何“输入数字”的提示处（编号、月龄、健康、亲密度、排序方式、菜单选择等），输入 `q` 或 `Q` 回车，即可取消当前操作并返回主菜单/上一级菜单；子菜单里的 `0` 仍然表示返回。加载/保存时输入文件名处输入 `q` 也会取消。

**注意：** 昵称、区域、花色、性格这些文本字段没有把 `q` 当取消，避免把正常的猫名误判；如果要中途取消，请在进入该功能后的第一个编号/数字提示处输入 `q`。

## 3. 工程结构

```
CatManager/
├─ CatManager.cbp      Code::Blocks 工程
├─ main.c              菜单、输入辅助
├─ cat.h               结构体与函数声明
├─ list.c              单链表核心
├─ file.c              文件加载/保存
├─ crud.c              新增、删除、修改、查询
├─ feature.c           投喂、过一天、领养匹配
├─ stats.c             打印、排序、统计
├─ cats_sample.txt     样例数据（10 条）
├─ CatManager.exe      已编译的可执行程序（Windows）
├─ README.md           本文件
├─ .gitignore          忽略 bin/obj/exe
└─ docs/
   ├─ design.md        设计说明
   ├─ test_cases.md    综合测试用例
   ├─ debug_log.md     调试记录
   ├─ development_log.md 开发日志
   ├─ division.md      小组分工
   ├─ ai_usage.md      AI 使用说明
   ├─ 个人讲解视频提纲.md 个人讲解视频要点
   ├─ A-测试说明.md
   ├─ B-测试说明.md
   ├─ C-测试说明.md
   └─ D-测试说明.md
```

## 4. 编译与运行

**方法一：Code::Blocks**

1. 用 Code::Blocks 打开 `CatManager.cbp`。
2. 按 `F9`（Build and run）。
3. 首次运行选 `1`，输入 `cats_sample.txt` 加载样例数据。

**方法二：命令行（MinGW GCC）**

```bash
gcc -std=c99 -Wall -Wextra -o CatManager.exe main.c list.c file.c crud.c feature.c stats.c
CatManager.exe
```

**中文乱码：** 工程按 UTF-8 保存，`main.c` 开头调用 `system("chcp 65001 > nul");`。如果控制台仍乱码，可按 `docs/design.md` 的编码约定统一改成 GBK/ANSI，但全组必须统一。

## 5. 样例数据格式

`cats_sample.txt` 一行一只猫，空格分隔，12 个字段：

```
id name area color temper age_month health intimacy sterilized adopted days_since_fed feed_count
```

示例：

```
1 橘座 一食堂后门 橘白 亲人 24 85 60 1 0 2 17
8 豆豆 七号宿舍楼 奶牛 粘人 14 88 90 1 1 0 60
```

字段说明：

| 字段 | 含义 |
|---|---|
| `id` | 档案编号，唯一 |
| `name` | 昵称 |
| `area` | 常驻区域 |
| `color` | 花色 |
| `temper` | 性格 |
| `age_month` | 估计月龄 |
| `health` | 健康值 0~100 |
| `intimacy` | 亲密度 0~100 |
| `sterilized` | 是否绝育 0/1 |
| `adopted` | 是否被领养 0/1 |
| `days_since_fed` | 距上次投喂天数 |
| `feed_count` | 累计投喂次数 |

注意：`name`/`area`/`color`/`temper` 内部不能有空格（空格是字段分隔符），例如区域写“一食堂后门”。

## 6. 数据结构

```c
typedef struct Cat {
    int  id;
    char name[NAME_LEN];
    char area[AREA_LEN];
    char color[COLOR_LEN];
    char temper[TEMPER_LEN];
    int  age_month;
    int  health;
    int  intimacy;
    int  sterilized;
    int  adopted;
    int  days_since_fed;
    int  feed_count;
    struct Cat *next;
} Cat;
```

- `g_head` 是**哑头节点**（不存数据），`g_head->next` 才是第一只猫。
- 哑头节点的好处：删除任何节点时都有前驱，删除头节点不用改 `g_head`，逻辑统一。
- 所有真实节点在堆区用 `malloc` 创建，退出/重新加载时用 `free` 释放。

## 7. 模块与函数

| 文件 | 负责人 | 主要函数 |
|---|---|---|
| `main.c` | A | 菜单、`readInt`、`readLine`、`waitEnter`、`clearScreen` |
| `list.c` | A | `initList`、`freeList`、`findById`、`appendCat`、`deleteById`、`countCats` |
| `file.c` | A | `loadCats`、`saveCats` |
| `crud.c` | B | `addCat`、`deleteCat`、`modifyCat`、`queryCat` |
| `feature.c` | C | `feedCat`、`nextDay`、`matchAdopter` |
| `stats.c` | D | `printCat`、`printAllCats`、`sortCats`、`showStats` |

**核心算法：**

- 领养匹配：`40*区域 + 30*花色 + 20*性格 + 亲密度/5`，只考虑未领养且健康 >= 60 的猫，取前 3 名。
- 过一天：跳过已领养，断粮天数 +1；>3 天健康 -1，>7 天预警，>10 天亲密度 -2。
- 排序：只交换数据域，不交换 `next`，排序后链表结构不变。
- 统计：总数、领养率、绝育率、平均健康/亲密度、区域分布、断粮 Top3。

## 8. 小组分工

| 成员 | 学号 | 负责 |
|---|---|---|
| A 蓝宇舟（组长/集成） | 26123657 | `main.c` `list.c` `file.c`，集成与最终打包 |
| B 徐海翔 | 26123670 | `crud.c` |
| C 于子钦 | 26123668 | `feature.c` |
| D 叶浩然 | 26123636 | `stats.c`，测试与 PPT |

> 各模块的详细测试见 `docs/A-D 测试说明`；每位成员负责讲解自己模块的代码。

## 9. 测试与文档

- 综合测试用例：`docs/test_cases.md`
- 模块测试说明：`docs/A-测试说明.md` 等四份
- 调试记录：`docs/debug_log.md`
- 开发日志：`docs/development_log.md`
- 设计说明：`docs/design.md`
- AI 使用说明：`docs/ai_usage.md`
- 个人讲解视频提纲：`docs/个人讲解视频提纲.md`

## 10. 说明

- `CatManager.exe` 是用 MinGW GCC 预先编译好的版本；换机器或修改代码后，以 Code::Blocks 重新编译的为准。
- `cats_out.txt` 是运行时的保存文件，已加入 `.gitignore`，不要提交。
- 运行时先加载 `cats_sample.txt`，修改后再保存到 `cats_out.txt`，避免把样例数据覆盖掉。
