## 前言

过于难调，所以使用了前面已经过了的 [@lishujia 大佬的代码](https://www.luogu.com.cn/record/166478286) 进行对拍，在此感谢~~但是未经许可，应该问题不大~~。

总有种奇怪预感，感觉把题放上洛谷的 [Loser_Syx](https://www.luogu.com.cn/user/852144) 比我强？

## ~~序章 序言~~

一些定义：

* $a_i$ 第 $i$ 个点使用探测器的值。

## ~~序章 第一幕~~

>  省流：用换根 `dp` 把不可能的点去掉。

发现每个点 $i$ 其实有一个大小为返回值的“圈”，表示所有宝藏都在这个圈之内。给这些圈取个 **交集**，那么不在这个交集内的点有宝藏的概率自然为 $0$。

但是对每个点暴力求出到 **其他所有点** 的距离时间复杂度高达 $O(n^2)$，故采用换根的方法。

当我们确定了一个根后，在每个点 $i$ 设一个倒计时，每往上一步倒计时 $-1$，如果根的最小倒计时 $<0$，就表示有一个“圈”不包含根节点。

假设 $dp_u$ 是 $u$ 子树内所有点到 u 的最小倒计时，转移式易得：$dp_u = \min\{a_u,dp_v-1\}$。

换根的时候先存下 $u$ 的所有子节点，然后转移的时候用前后缀最小值重新计算 $dp_u$ 即可。

## ~~序章 第二幕~~

显然：剩下的是一个连通块（还是一棵树），而且剩下的每个点都是有可能有宝藏的。

>  省流：一个合法的方案是一个包含一（或多）条小树直径的点集。

考虑这颗小树中任意一个节点 $u$，离它最远的点（集）一定（都）是这颗小树上某条直径的端点，这个点（集）一定不为空。

这启发我们考虑小树的直径 $d$，对于一条直径的一个端点 $u$，都需要节点 $u'$ 有宝藏且 $dis_{u,u'}=a_u$。首先，因为直径的另一端点也在小树内，所以这个 $a_u \ge d$。其次，小树外的点不可能有宝藏，所以 $a_u \le d$。由这两个性质可以得出 $a_u=d$。所以直径另一端必定有宝藏。

如果有一条直径，它两端点都有宝藏，那其他点的限制也就随之满足了。所以我们要统计有几个点集包含小树的至少一条直径。

## ~~序章 第三幕~~

首先，不能作为直径端点的节点概率为 $\frac{1}{2}$，因为有没有它们都不改变合法性。

![](https://cdn.luogu.com.cn/upload/image_hosting/mva4flmy.png)

~~原谅我粗糙的画图技术~~

从 **直径的中心点** 外面有若干棵子树，这些子树中 **可做直径端点** 的节点分别有 $b_i$ 个，如果我们取的点全在 **同一个子树** 内，那这个方案是 **不合法** 的。

设一个 **可做直径端点** 的节点 $u$ 属于第 $i$ 棵从 **直径中点** 以下的子树，$m=\sum b_i$，那总方案数是 $2^m-\sum(2^{b_i}-1)-1$，意思是全部 $2^m$ 的方案数，减去所有选取的节点在同一子树的 **非空子集**，再减去全部不取的方案。对单节点的方案是 $2^{m-1}-2^{b_i-1}$ 的方案，所以概率是：

 $$P(u)=\frac{2^{m-1}-2^{b_i-1}}{2^m-\sum(2^{b_i}-1)-1}=\frac{2^{m-1}-2^{b_i-1}}{2^m-2^{b_i}-\sum_{j\not=i}(2^{b_j}-1)}>\frac{2^{m-1}-2^{b_i-1}}{2^m-2^{b_i}}=\frac{1}{2}$$

可以证明：对于任意的 $i$，$\sum_{j \not = i}2^{b_j}-1 > 0$。

所以剩下的点按照 $b_i$ 和节点编号双关键字排序即可。时间复杂度 $O(n\log n)$。

## Code

~~实在想不出变量和数组名了啊。芙芙天下第一可爱。~~

```cpp
// I love Furina forever!
# include <bits/stdc++.h>
# define inf 0x3f3f3f3f
# define maxn 500100
# define mod 1000000007
# define pb push_back
# define mem(a, val) memset(a, val, sizeof(a))
# define rep(i, j, k) for(int i = j; i <= k; ++i)
# define per(i, j, k) for(int i = j; i >= k; --i)
# define go(i, u) for(int i = head[u], v = to[i]; i; i = nxt[i], v = to[i])
using namespace std;

int n;
int head[maxn], to[maxn << 1], nxt[maxn << 1], tot;
int dep[maxn], dp[maxn], a[maxn];
bool vis[maxn];

inline void add_edge(int u, int v) {nxt[++tot] = head[u]; to[tot] = v; head[u] = tot;}

inline void dfs(int u, int fat) {
    dep[u] = dep[fat] + 1; dp[u] = a[u];
    go(i, u) if(v != fat) dfs(v, u), dp[u] = min(dp[u], dp[v] - 1);
}

inline void DFS(int u, int fat) {
    if(dp[u] >= 0) vis[u] = 1; int deg = 0, pos = 0;
    vector<int> son, pre, suf; son.clear(); pre.clear(); suf.clear(); son.pb(0); pre.pb(inf); suf.pb(inf);
    go(i, u) deg++, son.pb(v), pre.pb(dp[v] - 1), suf.pb(dp[v] - 1);
    pre.pb(inf); suf.pb(inf);
    rep(i, 1, deg) pre[i] = min(pre[i - 1], pre[i]);
    per(i, deg, 1) suf[i] = min(suf[i + 1], suf[i]);
    go(i, u) {
        ++pos;
        if(v != fat) {
            int tmp1 = dp[u], tmp2 = dp[v];
            dp[u] = min(a[u], min(pre[pos - 1], suf[pos + 1])); dp[v] = min(dp[v], dp[u] - 1);
            DFS(v, u);
            dp[u] = tmp1, dp[v] = tmp2;
        }
    }
}

namespace Solve {
    int fa[maxn][21];
    int dis1[maxn], dis2[maxn];
    int Max, Maxi, x, y, d;
    int Furina[maxn], Focalors[maxn];

    inline void dfs2(int u, int fat) {
        dep[u] = dep[fat] + 1; if(dep[u] >= Max) Max = dep[u], Maxi = u;
        go(i, u) if(v != fat && vis[v]) dfs2(v, u);
    }

    inline void dfs3(int u, int fat) {
        dep[u] = dep[fat] + 1; fa[u][0] = fat;
        rep(i, 1, 20) fa[u][i] = fa[fa[u][i - 1]][i - 1];
        go(i, u) if(v != fat && vis[v]) dfs3(v, u);
    }

    inline int LCA(int x, int y) {
        if(dep[x] < dep[y]) swap(x, y);
        per(i, 20, 0) if(dep[fa[x][i]] >= dep[y]) x = fa[x][i];
        per(i, 20, 0) if(fa[x][i] != fa[y][i]) x = fa[x][i], y = fa[y][i];
        return x == y ? x : fa[x][0];
    }

    inline int dis(int x, int y) {return dep[x] + dep[y] - dep[LCA(x, y)] * 2;}

    inline int Fountaine(int x) {
        int t = dep[x];
        per(i, 20, 0) if(dep[fa[x][i]] + dep[fa[x][i]] > t) x = fa[x][i];
        return x;
    }

    inline bool cmp(int x, int y) {
        return Focalors[Furina[x]] == Focalors[Furina[y]] ? x < y : Focalors[Furina[x]] < Focalors[Furina[y]];
    }

    inline void solve() {
        int s, cnt = 0;
        rep(i, 1, n) if(vis[i]) s = i, ++cnt;
        if(cnt == 1) {cout << s << ' '; rep(i, 1, n) if(i != s) cout << i << ' '; exit(0);}
        dep[0] = -1; dfs2(s, 0); x = Maxi; dfs2(x, 0); y = Maxi;
        dfs3(x, 0); d = dis(x, y);

        vector<int> Neuvillette; Neuvillette.clear();
        rep(i, 1, n) if(vis[i]) {
            dis1[i] = dis(i, x); dis2[i] = dis(i, y);
            if(dis1[i] == d || dis2[i] == d) {
                if(dis1[i] < d && dis2[i] == d) Furina[i] = x, Focalors[x]++;
                else Furina[i] = Fountaine(i), Focalors[Furina[i]]++;
                Neuvillette.pb(i);
            }
        }
        sort(Neuvillette.begin(), Neuvillette.end(), cmp);

        rep(i, 0, (int)Neuvillette.size() - 1) cout << Neuvillette[i] << ' ';
        rep(i, 1, n) if(vis[i] && dis1[i] != d && dis2[i] != d) cout << i << ' ';
        rep(i, 1, n) if(!vis[i]) cout << i << ' ';
        cout << '\n';
    }
} using namespace Solve;


signed main() {
//    freopen("piece.in", "r", stdin);
//    freopen("piece.out", "w", stdout);
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    cin >> n;
    rep(i, 1, n - 1) {int u, v; cin >> u >> v; add_edge(u, v); add_edge(v, u);}
    rep(i, 1, n) cin >> a[i];
    dfs(1, 1);
    DFS(1, 1);
    Solve::solve();
    return 0;
}

```
