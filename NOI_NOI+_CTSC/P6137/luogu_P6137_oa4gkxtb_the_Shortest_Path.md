## 形式化题意
给定一个平面直角坐标系，其中有若干个点，你只能在这些点之间移动，求任意两个点之间距离的和取模 $10^9$ 的结果。
## 思路
首先可能会想到搜索，但是枚举起点会超时，时间复杂度为 $O(n^3)$，尽管还能优化到 $O(n^2)$。~~那么就要想点不一样的。~~

如果把横坐标相同的点视为一个“横条”，把每个相邻的“横条”连边，那么你就得到了一棵树，在这棵树上进行树形 dp 即可，时间复杂度 $O(n\log n)$。
# 正解
```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
using namespace std;
const int mod = 1e9; // 注意奇怪的模数（没有 + 7）
int n, ans, x[100005], y[100005], dp[100005];
map <pii, int> mp; // 用 map 维护边
vector <pii> G[100005];
void dfs(int u, int fa) {
    dp[u] = 1;
    for (auto [v, id] : G[u]) {
        if (v != fa) {
            dfs(v, u);
            ans = (ans + dp[v] * (n - dp[v]) % mod * id % mod) % mod; // 答案统计
            dp[u] = (dp[u] + dp[v]) % mod; // 树形 dp
        }
    }
}
signed main() {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> x[i] >> y[i];
    for (int j = 0; j <= 1; j++) {
        mp.clear();
        for (int i = 1; i <= n; i++) G[i].clear();
        for (int i = 1; i <= n; i++) swap(x[i], y[i]), mp[{x[i], y[i]}] = i; // 调换横纵坐标
        for (int i = 1; i <= n; i++) {
            int a = mp[{x[i] + 1, y[i]}];
            if (a) G[a].push_back({i, 0}), G[i].push_back({a, 0}); // 不更新答案的连边
            a = mp[{x[i], y[i] + 1}];
            if (a && !(mp[{x[i] - 1, y[i]}] && mp[{x[i] - 1, y[i] + 1}])) G[a].push_back({i, 1}), G[i].push_back({a, 1}); // 更新答案的连边
        }
        dfs(1, -1);
    }
    cout << ans << "\n";
    return 0;
}
```
