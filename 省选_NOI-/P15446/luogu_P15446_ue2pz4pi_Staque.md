如何让 A 在消耗最少道具的情况下，最大概率地架住 B 的大拉？

首先我们发现这个期望是假的，博弈也是假的，预处理出落到各个节点的概率。

将 $u$ 视为根节点，考虑一个点从 $u$ 开始落，考虑什么时候必须获取信息。

显然，如果对于其子树的一个深度 $t$，满足此深度的点中有两个及以上的点，其儿子中存在叶子节点，则必须获取信息，否则你无法确定去的叶子节点可不可能接住，导致降低胜率。

我们接着发现它这个结构可以递归，我们只需要把最小满足条件深度的点都搜一遍，即可得出最小步数的增加点。

类似于标记永久化，我们最后再 dfs 一遍求出叶子的最小步数，跟概率相乘即可。

精细实现，可以做到大常数 $O(n)$。

::::success[AC Code]
```
#include <bits/stdc++.h>

bool MED;
#define FOR(i, j, k) for(int (i) = (j); (i) <= (k); (i)++)
#define RFOR(i, j, k) for(int (i) = (j); (i) >= (k); (i)--)
#define debug(...) fprintf(stderr, ##__VA_ARGS__)

using i64 = long long;
using u64 = unsigned long long;
using u32 = unsigned int;
using uc = unsigned char;
using db = double;
using i128 = __int128;
using namespace std;

#define PIV pair<int, vector<int>>
#define fir first
#define sec second
const int N = 1000005, mod = 1e9 + 7;
int n, dep[N], que[N], hh, tt, vis[N], fa[N], FL[N];
i64 fac[N], ifac[N], inv[N], F[N], g[N], col[N];
vector<int> G[N];

i64 qpow(i64 x, int y) {
    i64 res = 1;
    while(y) {
        if(y & 1) res = res * x % mod;
        x = x * x % mod, y >>= 1;
    } return res;
}

PIV bfs(int S) { // 找到第一个儿子有叶节点的后代，返回所有此深度的点
    hh = 0, tt = 0, que[0] = S;
    int fl = 0, ft = 0; vector<int> res;
    while(hh <= tt) {
        int u = que[hh++];
        if(fl && dep[u] > fl) break;
        col[dep[u]] += FL[u];
        if(col[dep[u]] >= 2 && !ft) {
            fl = dep[u], ft = 1;
            int p = hh - 2;
            while(p > -1 && dep[que[p]] == fl) res.push_back(que[p--]);
        }
        if(dep[u] == fl) res.push_back(u);
        for(auto v : G[u]) {
            if(v == fa[u]) continue;
            if((!fl) || dep[v] <= fl) que[++tt] = v;
        }
    }
    FOR(i, 0, tt) col[dep[que[i]]] = 0;
    return {fl, res};
}

void dfs1(int u, int f) {
    fa[u] = f, dep[u] = dep[f] + 1;
    for(auto v : G[u]) {
        if(v == f) continue;
        if(G[v].size() == 1) FL[u] = 1;
        F[v] = F[u] * inv[G[u].size() - 1 + (u == 1)] % mod;
        dfs1(v, u);
    }
}

i64 res = 0;
void dfs2(int u) {
    PIV w = bfs(u);
    for(auto v : w.sec) g[v] = g[u] + 1, dfs2(v);
}

void dfs3(int u, i64 s) {
    if(u != 1 && G[u].size() == 1) res = (res + s * F[u] % mod) % mod;
    if(~g[u]) s = g[u];
    for(auto v : G[u]) if(v ^ fa[u]) dfs3(v, s);
}

void Main() {
    memset(g, -1, sizeof g); g[1] = 0;
    fac[0] = ifac[0] = inv[0] = 1;
    FOR(i, 1, N - 1) fac[i] = fac[i - 1] * i % mod;
    ifac[N - 1] = qpow(fac[N - 1], mod - 2);
    RFOR(i, N - 2, 1) ifac[i] = ifac[i + 1] * (i + 1) % mod;
    RFOR(i, N - 1, 1) inv[i] = fac[i - 1] * ifac[i] % mod;

    cin >> n;
    FOR(i, 1, n - 1) {
        int x, y; cin >> x >> y;
        G[x].push_back(y), G[y].push_back(x);
    }

    F[1] = 1;
    dfs1(1, 0), dfs2(1), dfs3(1, 0);
    cout << res << "\n";
}

bool MST;
signed main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie();
    fprintf(stderr, "%.3lf MB\n", (&MED - &MST) / 1048576.0);
    int TC = 1; while (TC--) Main();
    return 0;
}
```
::::
