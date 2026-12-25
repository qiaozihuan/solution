### 1. 怎么想？

本题非常好想的一点，就是“续掉每一个 aaa 的最大值”。看题目给的样例解释就可以知道：续掉每一个 aaa 的最大值就是其子树内的所有数从小到大排序，再将每个数乘上它的排名，最后加和就可以了。当时看到其他题解，这里是真的没懂，于是给出下面的形式化的解释：

对于一个节点，设其子树（包含自身）内的各个节点的值分别为 $x_1, x_2, x_3, \dots , x_n$，其从小到大的排列为 $a_1, a_2, a_3, \dots , a_n$。则这个节点的最大贡献即为：

$$
contribute_i = \sum\limits_{i = 1}^n (a_i\times i)
$$

但是对每一课子树进行操作，那空间不得爆炸？

所以我们这么来考虑：

首先明确一点，本题中，我们用 $tree_p$ 来表示每一个树上的节点的权值，也就是其子树的大小；用 $wt_p$ 表示输入中每一个点的权值大小，也就是 aaa 的码力值。

1. 对于所有节点中权值最大的节点，在所有的子树中，他都是最大的，所以他对总和的贡献就是它的所有父亲和祖父节点的 $tree$ 值的总和。
2. 然后，对于最大的，我们要将其删去。但是怎么删掉呢？很好想的一点就是将它的所有父亲节点的子树的大小减一。因为一个数的贡献只和它在每个子树内的排名有关，所以，只要将比一个数大的所有节点先考虑完，这个节点就可以直接看作当前的最大的节点了。

所以，我们可以这么来写：

### 2. 怎么写？

根据上面的思路，我们列出以下的步骤：

1. 建树，按照题目的输入构建边的关系。初始值赋为其子树的大小。
2. 将每一个节点的题目输入的值从大到小排序，并依次考虑。每做完一个节点，就将其到根节点的路径上的所有节点的 $tree_p$ 减一，其贡献就是减一之前的路径上的所有节点的权值之和乘以其输入的数值（这个地方真的很绕，强烈建议看代码中的 main 函数来理解），用公式来说就是：

$$
contribute_p = (\sum\limits_{i \in S} tree_i) \times wt_p
$$

### 3. 将答案累加，最后输出。

下面是快乐的代码时间：

```cpp
#include <bits/stdc++.h>

#define N 1000010
#define ENDL putchar('\n')

#define mid ((l + r) >> 1)
#define ls (p << 1)
#define rs (p << 1 | 1)

#define gc() getchar()
using namespace std;

int n, r, MOD;
int nxt[N], head[N], to[N], w[N];
int top[N];
int si[N], fa[N], id[N], son[N], wt[N], dep[N];
int cnt = 0, e = 0;
int tree[N << 2], siz[N << 2], lazy[N << 2];

struct node {
    int val, id;
}a[N];

inline int read() {
    int x = 0, f = 1;
    char ch = gc();
    while(ch < '0' || ch > '9') {
        if(ch == '-') {
            f = -1;
        }
        ch = gc();
    }
    while(ch >= '0' && ch <= '9') {
        x = (x << 3) + (x << 1) + (ch ^ 48);
        ch = gc();
    }
    return x * f;
}

inline void write(int x) {
    if(x < 0) {
        putchar('-');
        x = -x;
    }
    if(x > 9)
        write(x / 10);
    putchar(x % 10 + '0');
}


inline void add(int &a, int b) {
    a = (a + b) % MOD;
}


inline void upd(int p) {
    tree[p] = (tree[ls] + tree[rs]) % MOD;
}

inline void upds(int p) {
    siz[p] = siz[ls] + siz[rs];
}

inline void pushd(int p) {
    if(!lazy[p])
        return;

    add(tree[ls], siz[ls] * lazy[p] % MOD);
    add(tree[rs], siz[rs] * lazy[p] % MOD);

    add(lazy[ls], lazy[p]);
    add(lazy[rs], lazy[p]);

    lazy[p] = 0;
}

inline void build(int p, int l, int r) {
    if(l == r) {
        tree[p] = wt[l];
        siz[p] = 1;
        lazy[p] = 0;
        return;
    }
    build(ls, l, mid);
    build(rs, mid + 1, r);
    upd(p);
    upds(p);
}

inline void mdf(int p, int l, int r, int ql, int qr, int x) {
    if(ql <= l && r <= qr) {
        add(tree[p], siz[p] * x % MOD);
        add(lazy[p], x);
        return;
    }
    pushd(p);
    if(ql <= mid) {
        mdf(ls, l, mid, ql, qr, x);
    }
    if(qr > mid) {
        mdf(rs, mid + 1, r, ql, qr, x);
    }
    upd(p);
}

inline long long qry(int p, int l, int r, int ql, int qr) {
    if(ql <= l && r <= qr) {
        return tree[p];
    }
    pushd(p);
    int sum = 0;
    if(ql <= mid) {
        add(sum, qry(ls, l, mid, ql, qr));
    }
    if(qr > mid) {
        add(sum, qry(rs, mid + 1, r, ql, qr));
    }
    return sum;
}


inline void add_edge(int u, int v) {
    nxt[++e] = head[u];
    head[u] = e;
    to[e] = v;
}

inline void dfs1(int p, int pre, int depth) {
    dep[p] = depth;
    fa[p] = pre;
    si[p] = 1;
    int maxx = -1;

    for(int i = head[p]; i; i = nxt[i]) {
        int v = to[i];
        if(v != pre) {
            dfs1(v, p, depth + 1);
            si[p] += si[v];
            if(si[v] > maxx) {
                maxx = si[v];
                son[p] = v;
            }
        }
    }
}

inline void dfs2(int p, int topp) {
    id[p] = ++cnt;
    wt[id[p]] = si[p];
    top[p] = topp;
    if(!son[p])
        return;
    dfs2(son[p], topp);
    for(int i = head[p]; i; i = nxt[i]) {
        int v = to[i];
        if(v != son[p] && v != fa[p]) {
            dfs2(v, v);
        }
    }
}


inline void modify1(int l, int r, int x) {
    x %= MOD;
    while(top[l] != top[r]) {
        if(dep[top[l]] < dep[top[r]]) {
            swap(l, r);
        }
        mdf(1, 1, n, id[top[l]], id[l], x);
        l = fa[top[l]];
    }
    if(dep[l] > dep[r])
        swap(l, r);
    mdf(1, 1, n, id[l], id[r], x);
}

inline int query1(int l, int r) {
    int sum = 0;
    while(top[l] != top[r]) {
        if(dep[top[l]] < dep[top[r]]) {
            swap(l, r);
        }
        add(sum, qry(1, 1, n, id[top[l]], id[l]));
        l = fa[top[l]];
    }
    if(dep[l] > dep[r])
        swap(l, r);
    add(sum, qry(1, 1, n, id[l], id[r]));
    return sum;
}

inline bool cmp(node x, node y) {
    return x.val > y.val;
}

signed main() {

    n = read();
    r = 1;
    MOD = 1000000007;
    int u, v;
    
    for(int i = 1; i <= n - 1; ++i) {
        
        u = read();
        v = read();
        add_edge(u, v);
        add_edge(v, u);
    }

    for(int i = 1; i <= n; ++i) {
        a[i].val = read();
        a[i].id = i;
    }

    sort(a + 1, a + n + 1, cmp);

    dfs1(r, 0, 1);
    dfs2(r, r);

    build(1, 1, n);

    long long ans = 0;

    for(int i = 1; i <= n; ++i) {
        ans += 1ll * a[i].val * query1(1, a[i].id) % MOD;
        ans %= MOD;
        modify1(1, a[i].id, -1);
    }

    write(ans);
    ENDL;

    return 0;
}
```
