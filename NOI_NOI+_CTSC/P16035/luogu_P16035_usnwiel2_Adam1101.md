UPD on 2026.11.19：原来写的题解被各位大佬喷爆了，重写一篇，各位轻喷。

### 题意简述
有一棵以 $1$ 为根的有 $n$ 个节点的树，每个节点有一个权值，每次操作把一个节点的儿子“合并”到自己身上，查询一个节点的深度。

合并，定义为把该节点的儿子节点的权值加到当前节点上，并删除这些节点，把这些节点的儿子接到当前节点上。

### 思路
首先，考虑文件夹合并对节点深度的影响。对 $x$ 进行合并，相当于把它子树内的所有节点（除了本身）的深度 $-1$，这显然可以通过在 DFS 序上用树状数组维护。

具体地，在预处理 DFS 的时候记录每个节点的时间戳 $rnk$，和子树大小 $siz$，把树“拍扁”到 DFS 序上，这样树上一个节点的子树就对应 DFS 序上的一段区间 $[rnk_x, rnk_x + siz_x - 1]$，用树状数组维护区间减法和单点查询即可。

下一步考虑怎么把子结点的权值加到自己身上，暴力的做法是直接枚举每个子结点，把其权值加到自己身上。

其实这就是对的，因为每次枚举完这个子结点后它就被删掉了，每个节点最多作为子结点被遍历一次，所以总复杂度 $O(n)$。

但这有个前提，就是我们要能快速把这个节点的子结点删除，并把其孙子节点接到自己上面。

这里直接暴力遍历每个子结点的儿子就不对了，因为遍历完后孙子不会被删除，可能再作为孙子被遍历多次，使复杂度达到 $O(n^2)$。

这时我们就需要一个能快速，最好是 $O(1)$ 地，把一段数据连接到另一段数据上的数据结构，想到链表。

把一条链表连接到另一条链表的尾端，只需要把其头指针指向目标链表的尾指针，这样是 $O(1)$ 的。

不想手写链表的话，也可以采用 `std::list`，它提供了 `splice` 函数用于拼接链表，只是常数比手写的大。

### 复杂度分析
树状数组维护区间加、单点查单次 $O(\log n)$，总 $O(m \log n)$。

每次“文件夹合并”时遍历子结点，每个节点最多作为子结点被遍历一次，复杂度均摊 $O(n)$。

总时间复杂度 $O(m \log n)$，空间线性。

### 代码实现
```
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
constexpr int N = 5e5 + 10;

list<int> g[N];  // 偷懒使用 std::list 实现链表。
int rnk[N], siz[N], dep[N];
ll data[N];
int timer;

void Dfs(int x) {  // DFS 序。
    siz[x] = 1;
    rnk[x] = ++timer;  // 记录 DFS 时间戳。
    for (auto y : g[x]) {
        dep[y] = dep[x] + 1;  // 深度是维护的信息。
        Dfs(y);
        siz[x] += siz[y];
    }
}

class FenwickTree {  // 树状数组模板。
public:
    FenwickTree(int n = 0) : n_(n) { Resize(n_); }

    void Resize(int n) {
        n_ = n;
        fill(tr_ + 1, tr_ + n_ + 1, 0);
    }

    void Add(int x, int k) {
        for (; x <= n_; x += x & -x) tr_[x] += k;
    }

    int Query(int x) {
        int ans = 0;
        for (; x; x -= x & -x) ans += tr_[x];
        return ans;
    }

private:
    int n_;
    int tr_[N];
} tr;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    tr.Resize(n);
    for (int i = 2; i <= n; ++i) {
        int fa;
        cin >> fa;
        g[fa].push_back(i);
    }
    for (int i = 1; i <= n; ++i) cin >> data[i];

    dep[1] = 1;
    Dfs(1);

    while (m--) {
        int op, x;
        cin >> op >> x;
        if (op == 1) {
            list<int> sons;
            sons.swap(g[x]);  // 删除原儿子，保存在 sons 里。
            for (auto y : sons) {
                data[x] += data[y];
                g[x].splice(g[x].end(), g[y]);  // 表示将 g[y] 连接到 g[x].end() 上。
            }

            tr.Add(rnk[x] + 1, -1);  // 树状数组区间加
            tr.Add(rnk[x] + siz[x], 1);

            cout << g[x].size() << ' ' << data[x] << '\n';
        } else {
            cout << dep[x] + tr.Query(rnk[x]) << '\n';  // 树状数组只维护增减量，输出时加上原深度。
        }
    }
}
```

~~人丑常数大，反正没有其他三篇题解跑得快。~~

说句闲话，[西西艾弗有限公司](https://www.ccf.org.cn/cbw/ccf-press/2022-02-14/755077.shtml)竟然是真实存在的！

### 说明
由于本人实在太菜，在写这篇题解时犯了很多错误，给大家造成困扰，向大家致歉。

在此澄清：
1. 暴力地枚举每个孙子节点并把它连到自己身上是错误的，分析见上文，洛谷民间数据没有卡。
2. 本题确实不需要树剖，直接在 DFS 序上建立树状数组即可，本人看到子树加没有思考就用了树剖模板，谢罪。
