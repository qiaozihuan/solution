该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

给定若干条连接房屋的道路。从 $1$ 号房屋出发，构造一个经过每幢房屋恰好一次的顺序。每相邻两幢房屋之间按有无道路分成两类，整条访问路径的边至多换一次类型。

# 思路

从只含 $1$ 号房屋的路径开始，每次插入一幢还没访问的房屋。如果目前只有一种边，把新点接在路径末尾即可。新增的一条边如果与原来的类型不同，就在原来的末尾产生一次切换。路径只有一个点时，追加后仍没有切换。

困难在于路径已经切换过一次时，还要在哪里插入新点。设 $u$ 是切换处的点，前驱和后继分别为 $l$、$r$。令切换前的边为 $A$ 类，切换后的边为 $B$ 类。设新点为 $v$，先查询 $uv$ 的类型，再选择插在 $u$ 的哪一侧。

若 $uv$ 为 $A$ 类，把 $v$ 插在 $u$ 和 $r$ 之间，让 $uv$ 接在原来的 $A$ 段后面。此时唯一还要判断的是 $vr$。如果它是 $B$ 类，切换点就是 $v$。如果它是 $A$ 类，则 $A$ 段继续延长到 $r$，切换点移到 $r$。后一种情况若 $r$ 已是末尾，$B$ 段就消失了。

若 $uv$ 为 $B$ 类，把 $v$ 插在 $l$ 和 $u$ 之间，让 $vu$ 接在原来的 $B$ 段前面。若 $lv$ 是 $A$ 类，切换点为 $v$。若 $lv$ 是 $B$ 类，切换点移到 $l$，但当 $l$ 是开头时，$A$ 段消失。两种插入位置都在现有路径内部，开头始终是 $1$ 号点。每次只插入一个此前未访问的点，且保持至多一次切换。因此，依次插入 $2$ 到 $n$ 后得到合法顺序。

用链表保存访问路径，额外记录切换点的迭代器，路径只有一种边或尚无边时记为 `end()`。插入只查询常数条边。把各点的道路邻居排序后，可以用二分判断一条边是否是道路。

# 复杂度分析

邻接表排序用时 $O(n+m\log n)$。一次插入只进行常数次链表操作和二分查找，用时 $O(\log n)$。总时间复杂度为 $O((n+m)\log n)$，空间复杂度为 $O(n+m)$。

# 参考代码

插入构造参考了 NCPC 2022 赛题归档中 Nils Gustafsson 的实现。 [赛题归档](https://nordic.icpc.io/ncpc2022/)

```cpp
#include <algorithm>
#include <iostream>
#include <iterator>
#include <list>
#include <vector>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<vector<int>> adj(n + 1);
    for (int i = 0; i < m; ++i) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    for (auto &a : adj) sort(a.begin(), a.end());
    auto road = [&](int u, int v) {
        return binary_search(adj[u].begin(), adj[u].end(), v);
    };

    list<int> path{1};
    // end() 表示当前没有切换点。
    auto pivot = path.end();
    for (int v = 2; v <= n; ++v) {
        if (pivot == path.end()) {
            auto last = prev(path.end());
            if (last != path.begin() &&
                road(*prev(last), *last) != road(*last, v)) {
                pivot = last;
            }
            path.push_back(v);
            continue;
        }

        auto l = prev(pivot), r = next(pivot);
        const bool first = road(*l, *pivot);
        if (road(*pivot, v) == first) {
            auto at = path.insert(r, v);
            // 看新增边是否继续延长前一段。
            if (road(v, *r) != first) pivot = at;
            else pivot = (next(r) == path.end() ? path.end() : r);
        } else {
            auto at = path.insert(pivot, v);
            if (road(*l, v) == first) pivot = at;
            else pivot = (l == path.begin() ? path.end() : l);
        }
    }

    for (auto it = path.begin(); it != path.end(); ++it) {
        if (it != path.begin()) cout << ' ';
        cout << *it;
    }
    cout << '\n';
    return 0;
}
```
