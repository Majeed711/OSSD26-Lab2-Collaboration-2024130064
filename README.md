# OSSDP-Lab2

本仓库是《开源软件开发实践》Lab2 实验内容 2 的互评仓库（学号 2024130064），
包含教师仓库的全部题目文件，以及已修复的第 9 题 `possibleBipartition`。

## 目录说明

| 文件 | 说明 |
| --- | --- |
| `Solution9.java` | 第 9 题（可能的二分法）修复后的源代码 |
| `L2024130064_9_Test.java` | 第 9 题的 JUnit 5 单元测试类（11 个测试方法） |
| `TESTING.md` | 测试运行方法、修复说明与算法复杂度分析 |
| `pom.xml` | Maven 配置，只编译第 9 题及其测试类 |
| `Solution1.java` 等 | 教师仓库中的其他题目，保持原样 |

## 快速开始

需要 JDK 17 及以上版本和 Apache Maven 3.9 及以上版本。在仓库根目录执行：

```sh
mvn test
```

Windows（PowerShell、CMD 或 Git Bash）中命令相同。详细说明见 [TESTING.md](TESTING.md)。

## 评审记录

- 评审人：2024130080（MUTEB2）
- 评审内容：阅读了 `Solution9.java` 的四处修复与 `L2024130064_9_Test.java` 的测试设计。
  修复正确；测试采用等价类划分、边界值分析，并穷举 1 至 6 个顶点的全部简单无向图与
  独立的 BFS 二染色实现对照，覆盖充分。
- 本次修改：补充 README，说明仓库内容与目录结构，并指向 `TESTING.md`，
  方便第一次访问仓库的人快速找到运行方法。
