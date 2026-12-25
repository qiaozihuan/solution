考虑转化路径异或为 $0$，设 $d_i$ 为节点 $i$ 到根路径的异或和，那么一条路径 $(u,v)$ 异或和为 $0$ 等价于 $d_u=d_v$

问题转化为求每个联通分量中点权相同的二元组隔个数

删边不好处理，考虑反过来，即倒着枚举加边

合并两个联通分量时，新增的贡献为两个联通分量每种点权数量乘积

每个联通分量维护一个桶，启发式合并，时间复杂度 $\Theta(n\log^2n)$
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long lint;
const int N = 100011;
int n; vector<pair<int, lint>> e[N];
struct Edge {
    int u, v;
} arr[N], tmp[N];
lint ans[N];
int f[N]; map<int, lint> mp[N]; lint d[N];
void dfs(int u, int f) {
    for(auto x : e[u])
        if(x.first != f) {
            d[x.first] = d[u] ^ x.second;
            dfs(x.first, u);
        }
}
int find(int u) {return f[u] == u ? u : f[u] = find(f[u]);}
int main() {
    int i;
    scanf("%d", &n);
    for(i = 1; i < n; ++i) {
        int u, v; lint w;
        scanf("%d%d%lld", &u, &v, &w);
        tmp[i] = {u, v};
        e[u].emplace_back(make_pair(v, w));
        e[v].emplace_back(make_pair(u, w));
    }
    for(i = 1; i <= n; ++i) {
        int x;
        scanf("%d", &x);
        arr[i] = tmp[x];
    }
    lint cnt = 0;
    dfs(1, 0);
    for(i = 1; i <= n; ++i) {
        f[i] = i;
        mp[i][d[i]] = 1;
    }
    for(i = n - 1; i >= 1; --i) {
        int u = arr[i].u, v = arr[i].v;
        u = find(u);
        v = find(v);
        if(mp[u].size() > mp[v].size()) swap(u, v);
        for(auto [key, val] : mp[u]) {
            cnt += val * mp[v][key];
            mp[v][key] += val;
        }
        f[u] = v;
        ans[i - 1] = cnt;
    }
    for(i = 0; i < n; ++i) printf("%lld\n", ans[i]);
    return 0;
}
```
