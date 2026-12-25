# P11391 题解

## 分析

遇到这种有些不知所以然的问题，第一步应该建模转化。

考虑将每个三角形建模成点，“三角形相邻”这种二元关系建模成边。那么很显然，一类本质相同的简单回路就对应一个连通的导出子图。而连通导出子图的总数可以用一个典中典的树形 DP 求出来。以防有人不知道，我还是把 DP 方法写出来：

定义 $dp_i$ 为根为点 $i$ 的连通导出子图的数量。转移为：

$$$dp_u = \prod_{v\in son(u)}(dp_v+1)$$$

最终答案为 $\sum_{i=1}^{n}dp_i$。

于是问题就只剩下了建图——一个略有难度的模拟。题解区已经演示了很多种方法，我这里提供一种类似于拓扑排序的方法，从外围层层推进的过程中，从叶子到根节点层层连边。

## 代码实现

```cpp
#include <bits/stdc++.h>
#define int long long
#define loop(i, a, b) for(int i = (a) ; i <= (int)(b) ; i++)
#define rloop(i, a, b) for(int i = (a) ; i >= (int)(b) ; i--)
#define chkmax(a, b) a = max(a, (b))
#define chkmin(a, b) a = min(a, (b))
#define sz(x) ((int)(x.size()))
#define kth(x, y) (((x) >> (y - 1)) & 1)
using namespace std;
const int N = 2e5 + 5;
const int mod = 1e9 + 7;
int n, tot, pre[N], nxt[N], del[N], dp[N];
set<array<int, 2>> s;
map<array<int, 2>, int> mp;
queue<int> q;
vector<int> a[N];
void link(int x, int y) {
    nxt[x] = y, pre[y] = x;
}
array<int, 2> mk(int x, int y) {
    return {min(x, y), max(x, y)};
}
void add_triangle(int x, int y, int z) {
    if(mp.count(mk(x, y))) a[tot + 1].push_back(mp[mk(x, y)]);
    if(mp.count(mk(x, z))) a[tot + 1].push_back(mp[mk(x, z)]);
    if(mp.count(mk(y, z))) a[tot + 1].push_back(mp[mk(y, z)]);
    mp[mk(y, z)] = ++tot;
}
void dfs(int u) {
    dp[u] = 1;
    for(int v : a[u]) {
        dfs(v);
        (dp[u] *= (dp[v] + 1)) %= mod;
    }
}
signed main() {
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    cin >> n;
    for(int i = 1, u, v ; i <= n - 3 && cin >> u >> v ; i++) s.insert({min(u, v), max(u, v)});
    loop(i, 1, n - 1) link(i, i + 1), q.push(i);
    link(n, 1), q.push(n);
    while(q.size()) {
        int x = q.front(); q.pop();
        auto it = s.find(mk(pre[x], nxt[x]));
        if(it != s.end()) {
            add_triangle(x, pre[x], nxt[x]);
            s.erase(it); del[x] = 1;
            q.push(pre[x]), q.push(nxt[x]);
            link(pre[x], nxt[x]);
        }
    }
    vector<int> vec;
    loop(i, 1, n) if(!del[i]) vec.push_back(i);
    add_triangle(vec[0], vec[1], vec[2]);
    dfs(tot);
    int ans = 0;
    loop(i, 1, tot) (ans += dp[i]) %= mod;
    cout << ans << '\n';
    return 0;
}
```
