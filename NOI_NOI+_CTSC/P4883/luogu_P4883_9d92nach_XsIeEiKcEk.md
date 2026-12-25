如果只有区间求和和区间反转就是板子，直接记录 $sum$ 并使用懒标记即可，后者见[【模板】文艺平衡树](https://www.luogu.com.cn/problem/P3391)。可有区间异或该怎么办呢？\
考虑 [CF242E](https://www.luogu.com.cn/problem/CF242E) 的做法，在每个节点开一个 $cnt$ 数组，记录每一位的值。如果要异或就遍历每一位即可。\
但是异或时我们该怎么更新和呢？注意到异或相当于对每一位取反，所以若当前 $d$ 的第 $i$ 位为 $1$，就将 $cnt_i \gets sz - cnt_i$，其中 $cnt_i$ 为第 $i$ 位的和，$sz$ 为子树大小，就能完美取反了，最后再更新一下值。\
具体的实现看代码。

:::info[Code]{open}
```cpp line-numbers
#include <iostream>
#include <random>
#include <cstdlib>
#include <ctime>
#include <utility>
using namespace std;
using ll = long long;

#define ls(u) tree[u].lson
#define rs(u) tree[u].rson
#define pii pair<int, int>
#define st first
#define nd second

constexpr int MAXN = 1e5 + 10;

mt19937 rnd(time(0));
struct Treap {int cnt[20], sz, lson, rson, tag, Xor, val; ll sum, data;} tree[MAXN]; // FHQ Treap
int n, m, tot, root;

inline int newnode(int val) {
    tree[++tot].data = rnd(), tree[tot].val = tree[tot].sum = val, tree[tot].sz = 1, 
    ls(tot) = rs(tot) = tree[tot].tag = tree[tot].Xor = 0;
    for (register int i = 0; i <= 19; ++i) tree[tot].cnt[i] = val & 1, val >>= 1; // 预处理 cnt
    return tot;
}

inline void push_up(int u) {
    tree[u].sz = tree[ls(u)].sz + tree[rs(u)].sz + 1, 
    tree[u].sum = tree[ls(u)].sum + tree[rs(u)].sum + tree[u].val;
    int val = tree[u].val;
    for (register int i = 0; i <= 19; ++i) tree[u].cnt[i] = tree[ls(u)].cnt[i] + 
        tree[rs(u)].cnt[i] + (val & 1), val >>= 1; // 记得也要加上自己的 val
}

inline void change(int u, int d) {
    if (!u || !d) return ;
    tree[u].Xor ^= d, tree[u].val ^= d;
    ll res = 0;
    for (register int i = 0; i <= 19; ++i) {
        if (d & 1) tree[u].cnt[i] = tree[u].sz - tree[u].cnt[i]; // sz 代表它包括的节点数，所以要取反
        res += tree[u].cnt[i] * (1ll << i), d >>= 1;
    }
    tree[u].sum = res;
}

inline void push_down(int u) {
    if (tree[u].tag) {
        tree[u].tag = false, swap(ls(u), rs(u)); // 交换左右子树
        if (ls(u)) tree[ls(u)].tag ^= 1; if (rs(u)) tree[rs(u)].tag ^= 1; // 标记下传
    }
    if (tree[u].Xor) {
        if (ls(u)) change(ls(u), tree[u].Xor); if (rs(u)) change(rs(u), tree[u].Xor);
        tree[u].Xor = 0, push_up(u);
    }
}

inline int merge(int a, int b) { // 普通的合并
    if (!a || !b) return a + b;
    push_down(a), push_down(b);
    if (tree[a].data < tree[b].data) {rs(a) = merge(rs(a), b), push_up(a); return a;}
    else {ls(b) = merge(a, ls(b)), push_up(b); return b;}
}

inline pii split(int u, int rk) { // 普通的分裂
    if (!u) return {0, 0};
    push_down(u);
    if (tree[ls(u)].sz + 1 <= rk) {
        pii tmp = split(rs(u), rk - tree[ls(u)].sz - 1);
        rs(u) = tmp.st, push_up(u);
        return {u, tmp.nd};
    } else {
        pii tmp = split(ls(u), rk);
        ls(u) = tmp.nd, push_up(u);
        return {tmp.st, u};
    }
}

inline ll query_sum(int u, int l, int r) {
    pii tmp = split(u, l - 1), tmp2 = split(tmp.nd, r - l + 1);
    ll res = tree[tmp2.st].sum;
    root = merge(tmp.st, merge(tmp2.st, tmp2.nd));
    return res;
}

inline void reverse(int u, int l, int r) {
    pii tmp = split(u, l - 1), tmp2 = split(tmp.nd, r - l + 1); // 找到 [l, r] 的区间，下同
    tree[tmp2.st].tag ^= 1, root = merge(tmp.st, merge(tmp2.st, tmp2.nd));
}

inline void update(int u, int l, int r, int d) {
    pii tmp = split(u, l - 1), tmp2 = split(tmp.nd, r - l + 1);
    change(tmp2.st, d), root = merge(tmp.st, merge(tmp2.st, tmp2.nd));
}

int main() {
    ios :: sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    for (register int i = 1; i <= n; ++i) {
        int x;
        cin >> x, root = merge(root, newnode(x));
    }

    while (m--) {
        int op, l, r;
        cin >> op >> l >> r;
        if (op == 1) reverse(root, l, r);
        else if (op == 2) {
            int d;
            cin >> d, update(root, l, r, d);
        } else cout << query_sum(root, l, r) << '\n';
    }

    return 0;
}
```
:::

时间复杂度 $O((n + m) \log n \log V)$。
