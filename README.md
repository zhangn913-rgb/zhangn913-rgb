![Maverick — Time is the answer to everything. The curve traces slots 0, 1, 4 and 9.](https://raw.githubusercontent.com/zhangn913-rgb/zhangn913-rgb/main/assets/lookup.svg)

I'm **Maverick (张宁)**, a software engineering undergraduate at **Henan University of Economics and Law**. I build small programs in C++ and use Python to test how they handle edge cases.

**Languages** &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/c/c-original.svg">&nbsp;C &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/cplusplus/cplusplus-original.svg">&nbsp;C++ &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/python/python-original.svg">&nbsp;Python<br>
**Learning** &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/git/git-original.svg">&nbsp;Git &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/linux/linux-original.svg">&nbsp;Linux &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/mysql/mysql-original.svg">&nbsp;MySQL &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/fastapi/fastapi-original.svg">&nbsp;FastAPI

## [Member Hash Table](https://github.com/zhangn913-rgb/member-hash-table)

[C++20 source](https://github.com/zhangn913-rgb/member-hash-table/blob/main/src/main.cpp) · [Python tests](https://github.com/zhangn913-rgb/member-hash-table/blob/main/tests/smoke.py) · [Windows x64 release](https://github.com/zhangn913-rgb/member-hash-table/releases/latest)

I built a console app that looks up the same member three ways. Look up `M1023` in the sample data and you’ll retrace the curve in the banner.

| Lookup method | Search path | ID comparisons |
| --- | --- | ---: |
| Quadratic probing | Slots `0 → 1 → 4 → 9` | 4 |
| Separate chaining | First node in bucket `0` | 1 |
| Linear search | All four records in order | 4 |

**Delete `M1002` from slot 1 and try again.** Quadratic probing still visits four slots but compares only three IDs. One of the tests checks that the deletion marker lets the search continue to slot 9.

---

Off screen, I enjoy piano, city walks, badminton and tennis.

<details>
<summary>中文简介与项目</summary>

你好，我是**张宁**，也可以叫我 **Maverick**。我在**河南财经政法大学**读软件工程，平时用 C、C++ 和 Python 写程序，正在学习 Git、Linux、MySQL 和 FastAPI。

我用 C++20 写了[会员客户档案管理系统](https://github.com/zhangn913-rgb/member-hash-table)（[Windows x64 下载](https://github.com/zhangn913-rgb/member-hash-table/releases/latest)）。用初始数据查找 `M1023`，二次探测会经过 `0 → 1 → 4 → 9` 四个槽，链地址法在 0 号桶的表头就能找到，顺序查找则要比较四次。页首的曲线画的就是这次探测路径。

删除槽 1 的 `M1002` 后，查找仍会经过四个槽，但只需比较三次编号。[Python 测试](https://github.com/zhangn913-rgb/member-hash-table/blob/main/tests/smoke.py)还会检查保存后重新加载，以及插入失败时两张表能否保持一致。

课余我喜欢弹钢琴、在城市里散步，也打羽毛球和网球。

</details>
