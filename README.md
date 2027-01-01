![Maverick — Time is the answer to everything. The curve traces slots 0, 1, 4 and 9.](https://raw.githubusercontent.com/zhangn913-rgb/zhangn913-rgb/main/assets/lookup.svg)

I'm **Maverick (张宁)**, a software engineering undergraduate at **Henan University of Economics and Law**. I build small programs in C++ and use Python to test how they handle edge cases.

**Languages** &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/c/c-original.svg">&nbsp;C &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/cplusplus/cplusplus-original.svg">&nbsp;C++ &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/python/python-original.svg">&nbsp;Python<br>
**Learning** &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/git/git-original.svg">&nbsp;Git &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/linux/linux-original.svg">&nbsp;Linux &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/mysql/mysql-original.svg">&nbsp;MySQL &nbsp; <img alt="" width="21" height="21" align="absmiddle" src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/fastapi/fastapi-original.svg">&nbsp;FastAPI

## [Member Hash Table](https://github.com/zhangn913-rgb/member-hash-table)

I built a **C++20** console app for Windows that lets staff register members, update membership levels, search by ID, name or phone number, and delete records.

- **Search and grouping.** I indexed records by ID in two hash tables. Staff can also type part of a name or phone number to find a match. The app uses a dictionary of common Chinese surnames to group members by pinyin initial.
- **Storage and testing.** The app saves records to `members.txt` and reloads them at startup. [Python tests](https://github.com/zhangn913-rgb/member-hash-table/blob/main/tests/smoke.py) verify that the app rejects duplicate IDs, restores saved records after a restart and keeps both tables in sync when an insert fails.

[C++ source](https://github.com/zhangn913-rgb/member-hash-table/blob/main/src/main.cpp) · [Windows x64 release](https://github.com/zhangn913-rgb/member-hash-table/releases/latest)

I compared **quadratic probing** and **separate chaining** with linear search on the same four records. The banner traces the slots visited by quadratic probing when looking up `M1023`.

| Lookup method | Search path | ID comparisons |
| --- | --- | ---: |
| Quadratic probing | Slots `0 → 1 → 4 → 9` | 4 |
| Separate chaining | First node in bucket `0` | 1 |
| Linear search | All four records in order | 4 |

---

Off screen, I enjoy piano, city walks, badminton and tennis.

<details>
<summary>中文简介与项目</summary>

你好，我是**张宁**，也可以叫我 **Maverick**。我在**河南财经政法大学**读软件工程，平时用 C、C++ 和 Python 写程序，正在学习 Git、Linux、MySQL 和 FastAPI。

我用 **C++20** 开发了 Windows 控制台版[会员客户档案管理系统](https://github.com/zhangn913-rgb/member-hash-table)，支持会员登记、资料修改、档案查询和删除。

- **检索与分组**　我用二次探测法和链地址法分别实现了两张哈希表，按会员编号查找档案。姓名和手机号支持部分匹配，系统还能通过常见姓氏表识别拼音首字母并分组。
- **存储与测试**　系统将档案保存到 `members.txt`，下次启动时自动加载。[Python 自动化测试](https://github.com/zhangn913-rgb/member-hash-table/blob/main/tests/smoke.py)会检查系统能否拒绝重复编号、重启后恢复档案，并在插入失败时保持两张表的数据一致。

页首曲线展示了二次探测的查找路径。在四条示例档案中查找 `M1023` 时，程序依次访问 `0 → 1 → 4 → 9` 四个槽，链地址法在 0 号桶的表头就找到了这条记录。

[C++ 源码](https://github.com/zhangn913-rgb/member-hash-table/blob/main/src/main.cpp) · [Windows x64 下载](https://github.com/zhangn913-rgb/member-hash-table/releases/latest)

课余我喜欢弹钢琴、在城市里散步，也打羽毛球和网球。

</details>
