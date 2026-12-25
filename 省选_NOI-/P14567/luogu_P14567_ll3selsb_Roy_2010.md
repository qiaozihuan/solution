# P14567 区间
## 前言
试图竞选最麻烦的解法。
## 思路
首先，发现这道题保证 $f$ 单调不降，所以不难发现如果有一个区间 $(l, r)$，那么不管拓展成 $(l, r + 1)$ 还是 $(l - 1, r)$ 都是不优的。

由于这个结论很容易，所以只简单说明一下，拓展为 $(l, r + 1)$ 不优显然，拓展成 $(l - 1, r)$ 的话，考虑 $f$ 递增，则原来就在区间里的数的代价系数会增大，同时还在前面加上了一个新数，所以一定更劣。

所以只有极小的可行区间，即不被包含的可行区间是可以成为最优解的，接下来思考如何选出所有的极小可行区间。

接下来定义一种颜色 $c$ 的 $pre_c$ 为颜色为 $c$ 且编号最小的格子，$suf_c$ 为编号最大的格子。

然后发现困难之处在于难以描述限制关系，即如果选择了一个颜色在其中则 $[pre_c, suf_c]$ 格子的颜色都必须选择。

考虑使用图论算法描述限制，即选择一个颜色 $c$ 后必须选择那些颜色 $d$，就连一条从 $c$ 到 $d$ 的有向边，这样子只要找到最小的没有出度的分量即可，我们发现一个强连通分量要视为一个整体，而缩点后形成的图正是我们需要的，所以我们只要找到缩点后的图中没有出度的分量就可以了。

发现这些分量呈现包含趋势，所以大部分的分量都可以被“极小”这一条件去掉，只保留缩点后的图中没有出度的单点即可得到答案。

有人问那 $O(n)$ 个无出度单点每个都是一个区间，统计答案不是 $O(n ^ 2)$ 的吗。

实际上这些单点代表的区间两两不交，所以加起来长度不会超过原序列长度。

唯一的问题是建图，这样暴力建图是 $O(n ^ 2)$ 的，而且没有优化空间。

我们思考优化建图，建立 $n$ 个点代表原序列，每次将颜色节点向 $[pre_c, suf_c]$ 连边，表示选了这个颜色必须选这些格子，再将格子向对应颜色连边，表示一旦选了这个格子，则这个颜色也会被选择。

虽然这么做也是 $O(n ^ 2)$，但是熟悉线段树的同学应该发现了，可以使用线段树优化建图。

然后我们发现甚至不需要建立入树，只需要出树即可。

有人可能会问算出来的空间超出给定的限制了啊？实际上这题的空间远远不满，考虑非单点的颜色数量最多只有 $\frac{1}{2}n$，单就这一步考虑空间也是够的。

## Code
线段树优化建图加上求强连通分量，常数极大，但数据极水，跑的还蛮快。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define N (1000000)

struct Node {
    int v, nxt;
}mp[N * 40 + 5];
int h[N * 5 + 5], cnt = 0;

void Add(int u, int v) {
    mp[++cnt] = (Node){v, h[u]};
    h[u] = cnt;
}

#define ls (x << 1)
#define rs (x << 1 | 1)
int id[N + 5];
void Build(int x, int l, int r) {
    if (l == r) { id[l] = x; return; }
    int mid = l + r >> 1;
    Add(x, ls); Add(x, rs);
    Build(ls, l, mid);
    Build(rs, mid + 1, r);
}
void Update(int x, int l, int r, int ml, int mr, int k) {
    if (ml <= l && r <= mr) { return Add(k, x); }
    int mid = l + r >> 1;
    if (ml <= mid) Update(ls, l, mid, ml, mr, k);
    if (mr > mid) Update(rs, mid + 1, r, ml, mr, k);
}
#undef ls
#undef rs

int c[N + 5], val[N + 5], f[N + 5], l[N + 5], r[N + 5];
int stk[5 * N + 5], tp = 0;
bool ins[5 * N + 5];
int dfn[5 * N + 5], low[5 * N + 5], Times = 0;
int SCC[5 * N + 5], tot = 0;
void Tarjan(int u) {
    stk[++tp] = u; ins[u] = 1;
    dfn[u] = low[u] = ++Times;
    for (int i = h[u], v; i; i = mp[i].nxt) { v = mp[i].v;
        if (!dfn[v]) {
            Tarjan(v);
            low[u] = min(low[u], low[v]);
        }
        else if (ins[v]) {
            low[u] = min(low[u], dfn[v]);
        }
    }
    if (low[u] == dfn[u]) { ++tot;
        while (stk[tp] != u) {
            //printf("%d ", SCC[stk[tp]]);
            ins[stk[tp]] = 0;
            SCC[stk[tp--]] = tot;
        }
        //printf("%d\n", SCC[stk[tp]]);
        ins[stk[tp]] = 0;
        SCC[stk[tp--]] = tot;
    }
}

long long Solve(int ml, int mr) {
    long long res = 0;
    for (int i = ml; i <= mr; ++i) {
        res += 1ll * val[i] * f[i - ml + 1];
    }
    return res;
}

int In[5 * N + 5], le[5 * N + 5], ri[5 * N + 5];

int n;
int main() {
    //freopen("interval.in", "r", stdin);
    //freopen("interval.out", "w", stdout);
    scanf("%d", &n);
    for (int i = 1; i <= n; ++i) { scanf("%d", c + i); }
    for (int i = 1; i <= n; ++i) { scanf("%d", val + i); }
    for (int i = 1; i <= n; ++i) { scanf("%d", f + i); }
    memset(l, 0x3f, sizeof(l));
    memset(le, 0x3f, sizeof(le));
    for (int i = 1; i <= n; ++i) {
        l[c[i]] = min(l[c[i]], i);
        r[c[i]] = max(r[c[i]], i);
    }
    Build(1, 1, n);
    for (int i = 1; i <= n; ++i) { Add(id[i], 4 * N + c[i]); }
    for (int i = 1; i <= n; ++i) {
        if (l[i] <= n) {
            Update(1, 1, n, l[i], r[i], 4 * N + i);
        }
    }
    for (int i = 1; i <= 4 * N + n; ++i) {
        if (!dfn[i]) {
            Tarjan(i);
        }
    }
    for (int i = 1; i <= 4 * N + n; ++i) {
        if (i > 4 * N && l[i - 4 * N] <= n) {
            le[SCC[i]] = min(le[SCC[i]], l[i - 4 * N]);
            ri[SCC[i]] = max(ri[SCC[i]], r[i - 4 * N]);
        }
        for (int j = h[i]; j; j = mp[j].nxt) { int v = mp[j].v;
            if (SCC[i] == SCC[v]) { continue; }
            else {
                ++In[SCC[i]];
            }
        }
    }
    long long ans = 1e18;
    for (int i = 4 * N + 1; i <= 4 * N + n; ++i) {
        //cout << In[SCC[i]] << ' ' << le[SCC[i]] << '\n';
        if (In[SCC[i]] == 0 && le[SCC[i]] <= n) {
            ans = min(ans, Solve(le[SCC[i]], ri[SCC[i]]));
            ++In[SCC[i]];
        }
    }
    printf("%lld\n", ans);
    return 0;
}
```

时间复杂度 $O(n\log n)$，空间复杂度 $O(n\log n)$。
