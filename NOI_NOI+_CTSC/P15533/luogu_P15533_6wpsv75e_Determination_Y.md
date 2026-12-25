## 单次询问

首先注意到一次交友的过程只会添加若干条跳过 $E$ 的边。

因此对于原树上的路径，其中的所有 $I$ 是一定需要走的，剩下被分割成若干段的 $E$ 可以通过交友产生的边跳过一部分。

于是问题变成了给你一条两端不确定，中间全 $E$ 的链，问你过了 $t$ 天之后形成的图几次可以跳完。

并非严谨的证明：

> 我们称“一条边在原树上跳过了几条边”为这条边的“跳跃距离”。
>
> 一开始只有树边，每条边的“跳跃距离” $\in [1, 1]$；
>
> 第一天，所有走两次 $1$ 的路径两端会被连接，出现了若干“跳跃距离”为 $2$ 的边，每条边的“跳跃距离” $\in [1, 2]$；
> 
> 第二天，走的两条边长度都 $\in [1, 2]$，出现了“跳跃距离”最大为 $4$ 的边，每条边的“跳跃距离” $\in [1, 4]$；
>
> 以此类推，第 $t$ 天每条边的长度 $\in [1, 2^t]$。
>
> 需要注意的是边的长度不会超过这条链的长度。

所以得出结论：第 $t$ 天走长度为 $l$ 一条中间全 $E$ 的链所需的时间为 $\lfloor\frac{l}{2^t}\rfloor$。

同时我们还发现了优美性质：

> 图变化 $O(\log n)$ 次后，所有的 $E$ 链长度都会变成 $1$。
>
> 因此询问的 $T$ 可以对 $\log n$ 取 $\min$。

不过这里有个小问题：

对于两个端点分别是 $I$ 和 $E$ 的链，这么做显然没问题。

对于两个端点都是是 $I$ 且长度不为 $1$ 的路径，求出的时间需要对 $2$ 取 $\max$。（显然你不会直接连接两个 $I$）

那么总结一下单次询问的做法：

> 询问的 $T$ 对 $\log n$ 取 $\min$。
>
> 先把树上的链扣出来，按照 $I$ 分解成几个独立的部分；
>
> 考虑直接枚举 $T$ 天的情况，按照上面的式子算出当前这天每个部分需要几步跳完，加起来即可。

## 多次询问

首先把询问离线，求出每个询问的 $u, v$ 对应的 LCA，询问的链变成了：

$u$ $\to$ $u$ 到 LCA 上最后一个 $I$ $\to$ LCA 到 $v$ 上第一个 $I$ $\to$ $v$。

我们把询问以及其 LCA 分别放到树上的两个询问端点上。

### 两个点到 LCA 上最后一个 $I$

考虑把“两个点到 LCA 上最后一个 $I$”这段路径在各个 $t$ 上的贡献一次 dfs 求出来。

首先当前点上方第一个 $I$ 的深度是好做的，直接观察父节点是否是 $I$ ，如果不是直接继承父节点信息。

然后就可以求出对于每个 $t$ 当前节点走到上一个 $I$ 所需的时间。

倍增一下求出 $faI_{i,k}$ 表示节点 $i$ 向上第 $2^k$ 个 $I$ 的深度，$sum_{i,k,t}$ 表示节点 $i$ 在第 $t$ 天走到向上第 $2^k$ 个 $I$ 所需的时间。

然后就可以通过这个找到两个点分别走到 LCA 下最后一个 $I$ 所需的时间。

### LCA 两边的一小段

对于剩下一小段 $I$ 到 LCA 的一块，我们单独加入一个数组，最后算答案的时候合并两边一小段的长度再单独计算即可。

复杂度 $O(n\log^2 n + q\log n)$

## code

场上乱写的一大坨。

```cpp
#include <bits/stdc++.h>
#define pb push_back
#define fi first
#define se second
#define REP(i,a,b)    for(int i=(a);i<=(b);i++)
#define DEP(i,a,b)    for(int i=(a);i>=(b);i--)
#define REPc(i,a,b,c) for(int i=(a);i<=(b);i+=c)
#define DEPc(i,a,b,c) for(int i=(a);i>=(b);i-=c)
#define MIN(a,b) ((a)=min((a),(b)))
#define MAX(a,b) ((a)=max((a),(b)))
#define ADD(a,b) ((a)=((a)+(b))%mod)
#define MUL(a,b) ((a)=((a)*(b))%mod)
#define ALL(a)   (a).begin(),(a).end()
#define SZ(a)    (a).size()
#define int long long
using namespace std;
typedef pair<int,int> pii;
typedef long long ll;

namespace Yyydrasil {

    const int mxN = 1e5 + 5;
    int n, q, x, y, u[mxN], v[mxN], lc[mxN], T[mxN], ans[mxN];
    vector<int> edge[mxN];
    char a[mxN];

    int fa[mxN], dep[mxN], eular[2 * mxN], l[mxN], r[mxN], tot;
    void dfs(int u, int f) {
        fa[u] = f, dep[u] = dep[f] + 1;
        eular[++tot] = u, l[u] = r[u] = tot;
        for (auto v : edge[u]) {
            if (v != f) {
                dfs(v, u);
                eular[++tot] = u, r[u] = tot;
            }
        }
    }

    struct ST {
        int mn[22][2 * mxN], lg2[2 * mxN];
        void init() {
            REP(i, 2, tot) lg2[i] = lg2[i >> 1] + 1;
            REP(i, 1, tot) mn[0][i] = eular[i];
            REP(j, 1, 21) {
                REP(i, 1, tot) {
                    int p1 = mn[j - 1][i];
                    int p2 = mn[j - 1][min(tot, i + (1 << (j - 1)))];
                    if (dep[p1] < dep[p2]) mn[j][i] = p1;
                    else mn[j][i] = p2;
                }
            }
        }
        int lca(int u, int v) {
            if (l[u] > l[v]) swap(u, v);
            u = l[u], v = r[v];
            int len = lg2[v - u + 1];
            int p1 = mn[len][u];
            int p2 = mn[len][v - (1 << len) + 1];
            if (dep[p1] < dep[p2]) return p1;
            else return p2;
        }
    } st;

    int subIE(int x, int k) {
        if (x == 0) return 0;
        if ((x & ((1 << k) - 1)) == 0) return (x >> k);
        else return (x >> k) + 1;
    }

    int subII(int x, int k) {
        if (x == 0) return 0;
        if (x == 1) return 1;
        if ((x & ((1 << k) - 1)) == 0) return max(2ll, (x >> k));
        else return max(2ll, (x >> k) + 1);
    }

    int faI[mxN][19], sum[mxN][19][19], sumq[mxN][19], sum2[mxN];
    bool isE[mxN];
    vector<pii> query[mxN];
    void init_jump(int u) {
        faI[u][0] = (a[fa[u]] == 'I' ? fa[u] : faI[fa[u]][0]);
        REP(t, 0, 18) sum[u][0][t] = (a[u] == 'I' ? subII(dep[u] - dep[faI[u][0]], t) : subIE(dep[u] - dep[faI[u][0]], t));
        REP(j, 1, 18) {
            faI[u][j] = faI[faI[u][j - 1]][j - 1];
            REP(t, 0, 18) sum[u][j][t] = sum[u][j - 1][t] + sum[faI[u][j - 1]][j - 1][t];
        }
        for (auto qry : query[u]) {
            int p = u;
            DEP(j, 18, 0) {
                if (dep[faI[p][j]] >= dep[qry.se]) {
                    REP(t, 0, 18) sumq[qry.fi][t] += sum[p][j][t];
                    p = faI[p][j];
                }
            }
            sum2[qry.fi] += dep[p] - dep[qry.se];
            isE[qry.fi] |= (u == p && a[u] == 'E');
        }
        for (auto v : edge[u]) if (v != fa[u]) init_jump(v);
    }


    void main() {
        cin >> n >> q;
        REP(i, 1, n) cin >> a[i];
        REP(i, 1, n - 1) cin >> x >> y, edge[x].pb(y), edge[y].pb(x);
        dfs(1, 0), st.init();
        REP(i, 1, q) cin >> u[i] >> v[i] >> T[i], lc[i] = st.lca(u[i], v[i]), query[u[i]].pb({i, lc[i]}), query[v[i]].pb({i, lc[i]});
        init_jump(1);
        REP(i, 1, q) ans[i] = 0x3f3f3f3f;
        REP(t, 1, 18) {
            REP(i, 1, q) {
                if (t <= T[i]) {
                    MIN(ans[i], sumq[i][t] + (isE[i] ? subIE(sum2[i], t) : subII(sum2[i], t)) + t);
                }
            }
        }
        REP(i, 1, q) {
            cout << ans[i] << '\n';
        }
    }
}

signed main() {
    // freopen(".in", "r", stdin) ? void() : void();
    // freopen(".out", "w", stdout) ? void() : void();
    cin.tie(0) -> sync_with_stdio(false);
    int _T = 1;
    // cin >> _T;
    while (_T--) Yyydrasil::main();
    return 0;
}
```
