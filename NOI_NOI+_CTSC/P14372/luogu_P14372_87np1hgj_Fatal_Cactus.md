## 题意

给你一张 $n$ 个点 $m$ 条边的拓扑图，$Q$ 次询问，每次给出一个集合 $S$ 和一个点 $T$，问最长的以不在 $S$ 内的点开头、以 $T$ 结尾的链长度。$n,Q,\sum|S|\le 10^5, m\le 2\times 10^5$。

## sol

注意到 $|S|$ 总和一定，考虑对 $|S|$ 根号分治。对于 $|S|<B$，对每个点预处理出距离其长度前 $B$ 长的结点，合并信息的时候大力 sort。对于 $|S|\ge B$，总询问次数不会超过 $Q/B$ 次，直接暴力即可。取 $B=\sqrt n$，复杂度 $O(n\sqrt n\log n)$，飘过去了。

Code：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define rep(i, x, y) for (int i = (x); i <= (y); i++)
#define per(i, x, y) for (int i = (x); i >= (y); i--) 
// #define int long long
using ll = long long; using ull = unsigned long long;
inline int read() {
    char ch = getchar(); int s = 0, f = 1;
    while (!isdigit(ch)) {if (ch == '-') f = -1; ch = getchar();}
    while (isdigit(ch)) s = (s << 1) + (s << 3) + (ch ^ 48), ch = getchar();
    return s * f;
}
using aii = array<int, 2>;
constexpr int N = 1e5 + 5, B = 316;
int n, m, Q, f[N], ss[N]; vector<int> e1[N], e2[N], p, buc[N]; 
aii dp[N][B + 5]; bool mp[N]; 
signed main() {
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    n = read(), m = read(), Q = read();
    rep (i, 1, m) {
        int u = read(), v = read();
        e1[v].push_back(u); e2[u].push_back(v);
    }
    rep (u, 1, n) {
        vector<aii> ve; vector<int> vv;
        for (auto v : e1[u]) {
            rep (i, 1, B) {
                if (dp[v][i] == aii{0, 0}) break; int xx;
                buc[xx = dp[v][i][0] + 1].push_back(dp[v][i][1]);
                if (!mp[xx]) mp[xx] = 1, vv.push_back(xx);
            }
        } sort(vv.begin(), vv.end(), greater<int>{});
        for (auto to : vv) {
            mp[to] = 0;
            for (auto o : buc[to]) ve.push_back({to, o}); 
            buc[to].clear();
        } vv.clear();
        ve.push_back({0, u}); int c = 0, i = 0;
        while (vv.size() < B && c < ve.size() && ve[c][1]) {
            if (mp[ve[c][1]]) {c++; continue;}
            dp[u][++i] = ve[c]; mp[ve[c][1]] = 1, vv.push_back(ve[c][1]); c++;
        }
        for (auto to : vv) mp[to] = 0;
    }
    rep (jj, 1, Q) {
        int t = read(), y = read(), ans = -1; p.resize(y + 1);
        rep (i, 1, y) p[i] = read(), mp[p[i]] = 1;
        if (y < B) {
            rep (i, 1, B) if (dp[t][i][1] && !mp[dp[t][i][1]]) {
                ans = dp[t][i][0]; break;
            }
        } else { f[t] = 0;
            per (u, t, 1) {
                if (u ^ t) f[u] = -1e9;
                for (auto v : e2[u]) {
                    if (v > t) continue;
                    f[u] = max(f[u], f[v] + 1);
                } 
                if (!mp[u]) ans = max(ans, f[u]);
            }
        }
        cout << ans << '\n';
        rep (i, 1, y) mp[p[i]] = 0;
    }
    return 0;
}
```
