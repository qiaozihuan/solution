# P2276 [HNOI2002] 农场的果树

## 形式化题意

对于一个二叉树，按照先序遍历，依次将每个节点的左子树大小加入一个序列的右侧，可以得到唯一对应的序列（为了保证唯一对应，序列的开头加上总结点数。）（下文称大小序列）。现给出一个大小序列，求出字典序比它大的最小的大小序列。

## 题解

注：下文中左偏链，指的是所有孩子都是左孩子的链，右偏链同理。

根据大小序列的定义，可以发现：左偏链的大小序列是同节点数中最大的，右偏链的大小序列是同节点数中最小的。

这时可以完成一个特判：如果输入的是一棵左偏链，答案就是节点数 $ + 1 $ 的右偏链。

接下来考虑正常情况：

如何从输入序列还原成树？

递归处理，将读取到的下标 $ + 1 $ 就可以得到左子树的大小，拿总结点数 $ - $ 左子树大小 $ - $ 1 就可以得到右子树大小。

经过简单的观（zhu）察（yi）与（li）推（jing）导（ren），可以得出以下结论：

1. 修改右子树，优于修改左子树，优于修改根。（因为先序遍历是：根 $\rightarrow$ 左 $\rightarrow$ 右。）

2. 一个节点可以修改，当且仅当它有右子树。（因为题目需要使字典序更大，所以只能修改使得左子树更大。）

那么，可以在还原输入序列的时候，提前处理好最优的修改点。

具体如何修改？

分三类讨论：

1. 如果当前修改的点对应的编号，小于最优编号：该节点不用修改，递归处理左右子树即可。

2. 如果当前修改的点对应的编号，等于最优编号：该节点需要修改，将左子树大小 $ + 1 $，然后将两个孩子都变成右偏链。

3. 如果当前修改的点对应的编号，大于最优编号：该节点的子树需要变成右偏链。

不难证明，这个解法是正确的。时间复杂度线性。

## 示例代码

```cpp

#include <bits/stdc++.h>
using namespace std;
int seq[5010], n;
int inde, tot, l[5010], r[5010], last_able = 1 /* 最后可修改位置 */;
int ans[5010];
auto build_tree(int sz) -> int { // 返回该子树的根
    int id = ++tot;
    if (sz == 1) return id; // 叶子
    inde++; // 占领序列的一个点
    int lsiz = seq[inde + 1], rsiz = sz - lsiz - 1;
    if (rsiz) last_able = inde;
    if (lsiz) l[id] = build_tree(lsiz);
    if (rsiz) r[id] = build_tree(rsiz);
    return id;
}
auto solve(int sz) -> void {
    if (sz == 1) return;
    inde++;
    if (inde > last_able) { // 建立右链.
        ans[inde + 1] = 0;
        solve(sz - 1);
        return;
    }
    if (inde == last_able) { // 修改它
        int lsiz = seq[inde + 1] + 1, rsiz = sz - lsiz - 1;
        ans[inde + 1] = lsiz;
        if (lsiz) solve(lsiz);
        if (rsiz) solve(rsiz);
        return;
    }
    ans[inde + 1] = seq[inde + 1];
    int lsiz = ans[inde + 1], rsiz = sz - lsiz - 1;
    if (lsiz) solve(lsiz);
    if (rsiz) solve(rsiz);
}
auto main() -> int {
    while (cin >> seq[n + 1]) n++;
    // 特判: 节点数 + 1
    bool is_largest = true;
    for (int i = 1; i <= n && is_largest; i++) if (seq[i] != n - i + 1) is_largest = false;
    if (is_largest) { // 要到达下一个节点数
        cout << n + 1;
        for (int i = 1; i <= n; i++) cout << " 0";
        return 0;
    }
    build_tree(seq[1]);
    inde = 0;
    solve(seq[1]);
    ans[1] = seq[1];
    for (int i = 1; i <= inde + 1; i++) cout << ans[i] << ' ';
    return 0;
}

```
