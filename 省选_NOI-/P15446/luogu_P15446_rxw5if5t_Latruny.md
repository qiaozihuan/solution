## Preface

水篇题解攒点估值。

## Solution

由于小 B 随机向下移动，我们只需考虑小 A 将什么时候使用技能。

注意到，小 A 会在小 B 当前所在节点可能存在叶子儿子时使用一次技能。因为小 B 当前所在节点可能存在叶子儿子，由于小 A 知道树结构，小 A 可以在节点其中叶子儿子中任选一个进去，此时获胜概率更大。

由上，小 A 会在 **当前深度中存在叶子的父亲时** 使用一次技能。

我们考虑如何计算期望。只需将每个叶子到达需要技能次数的期望值相加即可。

到达一个节点的概率是易求的，树形 DP 即可。对于所用次数，我们枚举深度，若在当前根节点该深度下存在两个及以上有叶子儿子的节点，使用技能，并以这一深度的节点作为根节点继续遍历即可。具体实现见代码。

时间复杂度 $\mathcal{O}(n)$。

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;

constexpr int N = 1e6 + 5;
constexpr int p = 1e9 + 7;

int n, d, inv[N], f[N], F[N];
int dep[N], fa[N], cnt[N], rt[N], vis[N];
// rt 表示该点的根节点
// cnt 表示以该点为根节点该深度下有叶子儿子的节点个数  
vector<int> e[N], pos[N]; 

void dfs(int u, int ff) {
    d = max(d, dep[u] = dep[fa[u] = ff] + 1), pos[dep[u]].push_back(u);
    for(int v : e[u]) {
        if(v == ff) continue;
        f[v] = 1ll * f[u] * inv[e[u].size() - (ff != 0)] % p;
        dfs(v, u), vis[u] = e[v].size() == 1 ? 1 : vis[u];
    }
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);

    cin >> n, inv[1] = 1;
    for(int i = 2; i <= n; ++i) inv[i] = 1ll * (p - p / i) * inv[p % i] % p; 
    for(int i = 1; i < n; ++i) {
        int u, v;
        cin >> u >> v;
        e[u].push_back(v), e[v].push_back(u);
    }
    f[1] = 1, dfs(1, 0), rt[1] = 1;
    for(int i = 2; i <= d; ++i) {
        for(int u : pos[i]) {
            F[u] = F[rt[u] = rt[fa[u]]];
            if(vis[u]) ++cnt[rt[u]];
        }
        for(int u : pos[i])
            if(e[u].size() > 1 && cnt[rt[u]] > 1) 
                ++F[u], rt[u] = u;
        for(int u : pos[i]) if(vis[u]) --cnt[rt[fa[u]]];
    } 
    int ans = 0;
    for(int i = 2; i <= n; ++i) if(e[i].size() == 1)
        ans = (ans + 1ll * f[i] * F[i] % p) % p;
    cout << ans << '\n';

    return 0;
}
```

> 不是哥们！
