[Blog](https://www.cnblogs.com/zhr0102/p/19499887)

容斥好题，感觉思路很像 NOIP2024 T3。想的时候被 Sub3 的错排做法误导了一直没想到容斥。

区间不交的性质是很好的，这使得我们可以将区间包含的关系利用树形结构刻画。于是可以先建树，即如果 $u$ 包含了 $v$，那么连边 $u\to v$。

首先有一个结论：不同弱连通块的点不能互相选。证明可以考虑最右边的弱连通块，如果左边的男的选了右边的一个女的，那么右边必然存在一个男的找不到女朋友。

因此最后的答案是每个弱连通块的乘积。

下文中，我们规定配对是指给左端点（男）找右端点（女）。

考虑弱化限制，如果两个人能复合时该怎么做。手模样例后能够发现一个男的能配对的女的个数一定是这个节点的深度。于是此时的答案是 $\prod_{u\in T} \text{dep}_u$。

加入了不能复合的限制后，考虑容斥原理。

假设我们当前钦定复合的点集为 $S$，那么其容斥系数为 $(-1)^{|S|}$。如何计算其方案数呢？参考之前弱化限制的公式，可以想到答案是 $\prod_{u\in T} a_u$。其中 $a_u$ 表示 $\text{root}\to u$ 的路径上不在 $S$ 中的点的个数。如果 $u$ 在 $S$ 中则将 $a_u$ 赋值为 $-1$。

容易发现此时一种方案的容斥结果就是 $\prod_{u\in T}a_u$。我们考虑设计树形 DP 来维护这个式子。

因为一个节点 $a_u$ 的值与其到根链在 $S$ 中的个数有关，于是可以设计 DP：$dp_{u, i}$ 表示 $\text{root}\to u$ 的路径上（不包含 $u$ 自己）有 $i - 1$ 个点不在 $S$ 里的情况下，$\prod_{v\in \text{Subtree}_u}a_v$ 的值。转移可以进行分类讨论：
- 若 $u$ 在 $S$ 里，则 $dp_{u, i}\xleftarrow{+} -1\times \prod_{v \in \text{son}_u}dp_{v, i}$。
- 若 $u$ 不在 $S$ 里，则 $dp_{u, i}\xleftarrow{+} (i - 1 + 1)\times \prod_{v \in \text{son}_u}dp_{v, i+1}$。其中 $(i - 1 + 1)$ 的原因是 $u$ 依然能和自己配对。

转移即可。时间复杂度 $O(n^2)$。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int N = 6005;
const ll mod = 1e9 + 7;
int n, rd[N], dep[N];
ll dp[N][N], f[N];
pi seg[N];
vector<int> g[N];
void dfs(int u)
{
    if(g[u].size() == 0)
    {
        for(int i = 1; i <= dep[u]; i++) dp[u][i] = i - 1;
        return;
    }
    for(auto v : g[u])
    {
        dep[v] = dep[u] + 1;
        dfs(v);
    }
    for(int i = 1; i <= dep[u] + 1; i++) f[i] = 1;
    for(auto v : g[u])
        for(int i = 1; i <= dep[v]; i++)
            f[i] = (f[i] * dp[v][i]) % mod;
    for(int i = 1; i <= dep[u]; i++)
        dp[u][i] = ((f[i + 1] * i % mod - f[i]) % mod + mod) % mod;
}
void solve()
{
    cin >> n;
    for(int i = 1; i <= n; i++)
    {
        cin >> seg[i].fi >> seg[i].se;
        g[i].clear();
        rd[i] = 0;
    }
    if(n == 1)
    {
        cout << "0\n";
        return;
    }
    sort(seg + 1, seg + n + 1);
    for(int i = 1; i <= n; i++)
    {
        int nowl = i;
        for(int j = i + 1; j <= n; j++)
        {
            if(seg[j].se > seg[i].se) break;
            if(seg[j].fi > nowl)
            {
                g[i].push_back(j);
                rd[j]++;
                nowl = seg[j].se;
            }
        }
    }
    ll ans = 1;
    for(int i = 1; i <= n; i++)
    {
        if(rd[i]) continue;
        dep[i] = 1;
        dfs(i);
        ans = (ans * dp[i][1]) % mod;
    }
    cout << ans << "\n";
}
int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int t;
    cin >> t;
    while(t--) solve();
    return 0;
}
```
