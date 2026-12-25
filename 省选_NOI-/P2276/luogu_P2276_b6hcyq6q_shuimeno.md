# 题解 P2276
*[题目传送门](https://www.luogu.com.cn/problem/P2276)*

简单说一下题目意思：

每个节点存储自身左子树的节点总数。对整棵树进行**先序遍历**，仅记录非叶子节点的数值，构成编码序列。编码第一个数字为整棵树的**总**节点数 $n$，每一棵 $n$ 节点二叉树唯一对应一组编码。
给定一组编码，求出字典序紧随其后的二叉树编码。若不存在，则输出节点数量为 $n+1$ 的最小编码。

*弄清楚要干什么后，本题解题思路如下：*

本题核心采用**贪心策略**构造下一个字典序编码。
从后往前找到第一个可以增大的位置，将该位置数值 $+1$，其后所有位全部填合法最小值 $0$。该构造方式保证得到的序列字典序最小。
如果找不到可以修改的位置，说明不存在同节点数量更大的编码，直接输出节点数量为 $n+1$ 的**最小**编码。

***AC 代码如下：***~~就知道你想看这个~~
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5005;
int n, a[N], lc[N], rc[N], sz[N], idx;
vector<int> ans[N]; //变量名，没什么好说的
void build(int siz) {
    sz[++idx] = siz;  // 创建节点并记录子树大小
    int u = idx;
    if (siz == 1) return;
    int lsz = a[++n];
    int rsz = siz - lsz - 1;  // 右子树大小=总大小-左子树-根
    if (lsz > 0) {
        lc[u] = idx + 1;
        if (lsz > 1) build(lsz);
        else sz[++idx] = 1;
    }
    if (rsz > 0) {
        rc[u] = idx + 1;
        if (rsz > 1) build(rsz);
        else sz[++idx] = 1;
    }
}

// 寻找下一个字典序排列，返回是否找到
bool dfs(int u) {
    if (sz[u] == 2) {
        if (rc[u]) { ans[u].push_back(1); return true; }
        return false;
    }
    int lsz = sz[lc[u]], rsz = sz[rc[u]];
    if (rsz >= 2 && dfs(rc[u])) return true;
    if (lsz >= 2 && dfs(lc[u])) {
        for (int i = 1; i < sz[rc[u]]; ++i) ans[rc[u]].push_back(0);
        return true;
    }
    if (rc[u]) {  // 调整左右子树分配：左子树+1，右子树-1
        ans[u].push_back(lsz + 1);
        int rest = (rsz == 1 ? sz[u] - 2 : sz[u] - 3);
        for (int i = 1; i <= rest; ++i) ans[u].push_back(0);
        return true;
    }
    return false;
}
// 输出
void print(int u) {
    if (!u || sz[u] == 1) return;
    if (!ans[u].empty()) { for (int x : ans[u]) cout << x << " "; return; }  // 输出
    cout << sz[lc[u]] << " ";
    print(lc[u]);
    print(rc[u]);
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    while (cin >> a[++n]) {}
    n--;
    int root = a[1];
    n = 1;
    build(root);
    if (dfs(1)) {  // 下一个排列
        cout << idx << " ";
        print(1);
        cout << "\n";
    } else {  // 直接输出 n+1 个节点的最小编码
        cout << idx + 1 << " ";
        for (int i = 1; i <= idx; ++i) cout << 0 << " ";
        cout << "\n";
    }
    return 0;
}
