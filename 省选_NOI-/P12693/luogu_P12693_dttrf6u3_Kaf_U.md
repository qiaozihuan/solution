# P12693 Solution

wow，树剖板子！

## 题意

给定一棵树，点带权。要求支持以下两种操作：

- 操作 0：将以点 $u$ 为根的子树（下文类似的子树表述默认包含根）中所有节点的点权增加 $k$。
- 操作 1：给出 $k$ 条路径，其中第 $i$ 条路径的两个端点分别为为 $u_i$ 和 $v_i$。要求求出这 $k$ 条路径上的节点点权之和并对 $2^{31}$ 取模；如果多条路径之间有节点重合，则点权只计算一次。

## 思路

本题可以直接当成树剖板子练手题，所以需要前置知识 - [树链剖分](https://oi-wiki.org/graph/hld/)，推荐先写出模板题 [P3384 【模板】重链剖分/树链剖分](https://www.luogu.com.cn/problem/P3384)。

下文默认读者已基本掌握树剖操作，以及已理解如何通过对 DFS 序操作的方式将树上问题转化为区间问题。

---

### 操作 0

根据树剖的基础思想，树剖后可以通过在线段树上修改 / 查询连续的 DFS 序来转化为区间问题。

同时我们知道对于以某个节点为根的子树，其内部 DFS 序连续。

所以操作 0 是好做的，在线段树上对这段连续的区间修改即可。

### 操作 1

注意到操作 1 需要对重复的节点去重再计算贡献，那么这里有一个比较板的 trick：

考虑在跳链的时候先存储下所有操作区间，按左端点排序后扫一遍，排除掉所有重合的地方并合并为新的不重区间，得到所有去重后的操作区间，此时再查询即可。

没了。

时间复杂度 $\mathcal{O}(Qk \log^2 n)$。

## 代码

细节并不多。

```c++
#include <bits/stdc++.h>
#define break ({break;})
#define continue ({continue;})
#define return(x) ({return x;})
#define fi first
#define se second

using namespace std;
typedef long long i64;
typedef double f16;
typedef pair <int, int> pii;

const int N = 2e5 + 10;
const i64 P = 1ll << 31;
int n, q, fa[N], siz[N], hev[N], top[N], dfn[N], dcnt;
vector <int> g[N];

struct SGT
{
    struct node
    {
        int l, r;
        i64 sum;
    }; node tr[N << 2];
    i64 at[N << 2];

    #define ls(i) ((i) << 1)
    #define rs(i) ((i) << 1 | 1)
    #define len(i) (tr[i].r - tr[i].l + 1)
    #define mid(i) (tr[i].l + ((len (i) - 1) >> 1))

    void update (int u) { tr[u].sum = (tr[ls (u)].sum + tr[rs (u)].sum) % P; }

    void spread (int u)
    {
        if (!at[u]) return;
        tr[ls (u)].sum = (tr[ls (u)].sum + at[u] * len (ls (u)) % P) % P;
        tr[rs (u)].sum = (tr[rs (u)].sum + at[u] * len (rs (u)) % P) % P;
        at[ls (u)] = (at[ls (u)] + at[u]) % P;
        at[rs (u)] = (at[rs (u)] + at[u]) % P;
        at[u] = 0;
    }

    void build (int u, int l, int r)
    {
        tr[u].l = l, tr[u].r = r; at[u] = 0;
        if (l == r) return tr[u].sum = 0, void ();
        int m = mid (u);
        build (ls (u), l, m), build (rs (u), m + 1, r);
        update (u);
    }

    void modify (int u, int L, int R, i64 c)
    {
        if (L <= tr[u].l && tr[u].r <= R)
            return tr[u].sum = (tr[u].sum + c * len (u) % P) % P,
                   at[u] = (at[u] + c) % P, void ();
        spread (u);
        int m = mid (u);
        if (m >= L) modify (ls (u), L, R, c);
        if (m < R) modify (rs (u), L, R, c);
        update (u);
    }

    i64 query (int u, int L, int R)
    {
        if (L > R) return 0;
        if (L <= tr[u].l && tr[u].r <= R) return tr[u].sum;
        spread (u);
        int m = mid (u); i64 res = 0;
        if (m >= L) res = (res + query (ls (u), L, R)) % P;
        if (m < R) res = (res + query (rs (u), L, R)) % P;
        return res;
    }
}; SGT sgt;

void DFS0 (int u, int f)
{
    fa[u] = f, siz[u] = 1;
    for (int v : g[u])
    {
        if (v == f) continue;
        DFS0 (v, u);
        siz[u] += siz[v];
        if (siz[v] > siz[hev[u]])
            hev[u] = v;
    }
}

void DFS1 (int u, int f)
{
    dfn[u] = ++ dcnt;
    if (hev[u]) top[hev[u]] = top[u], DFS1 (hev[u], u);
    for (int v : g[u])
    {
        if (v == f || v == hev[u]) continue;
        top[v] = v;
        DFS1 (v, u);
    }
}

void LCA_modify_subtree (int u, i64 c)
{ sgt.modify (1, dfn[u], dfn[u] + siz[u] - 1, c); }

i64 LCA_query_sec (int k, vector <int> tu, vector <int> tv)
{
    vector <pii> sec, sec2;
    for (int i = 0; i < k; i ++)
    {
        int u = tu[i], v = tv[i];
        while (top[u] != top[v])
        {
            if (dfn[u] < dfn[v]) swap (u, v);
            sec.push_back ({dfn[top[u]], dfn[u]});
            u = fa[top[u]];
        }
        if (dfn[u] > dfn[v]) swap (u, v);
        sec.push_back ({dfn[u], dfn[v]});
    }

    sort (sec.begin (), sec.end ());
    sec2.push_back (sec[0]);
    int idx = 0;
    for (int i = 0; i < sec.size (); i ++)
    {
        if (sec[i].fi > sec2[idx].se) sec2.push_back (sec[i]), idx ++;
        else sec2[idx].se = max (sec2[idx].se, sec[i].se);
    }

    i64 res = 0;
    for (int i = 0; i < sec2.size (); i ++)
        res = (res + sgt.query (1, sec2[i].fi, sec2[i].se)) % P;
    return res;
}

int main ()
{
    cin >> n;
    for (int i = 1, u, v; i < n; i ++)
        cin >> u >> v, g[u].push_back (v), g[v].push_back (u);
    top[1] = 1, DFS0 (1, 0), DFS1 (1, 0);
    sgt.build (1, 1, n);
    
    cin >> q;
    while (q --)
    {
        int op, u; i64 k; cin >> op;
        if (!op) cin >> u >> k, LCA_modify_subtree (u, k);
        else
        {
            cin >> u;
            vector <int> tu (u), tv (u);
            for (int i = 0; i < u; i ++)
                cin >> tu[i] >> tv[i];
            cout << LCA_query_sec (u, tu, tv) << '\n';
        }
    }
    return 0;
}
```

题外话：本人曾经写过 [P3250 [HNOI2016] 网络](https://www.luogu.com.cn/problem/P3250) 这道题，其中有个正难则反的 trick，处理操作区间的方式和本题有些类似不过并不是那题的重点，读者若学有余力可以当作进阶练习。
