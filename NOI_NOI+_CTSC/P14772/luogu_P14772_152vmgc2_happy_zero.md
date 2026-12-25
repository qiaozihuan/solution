头好痒，感觉要长脑子了。

首先直接把整棵树包括危险点建出来是可行的。问题简述：给定一棵树和 $W$，每个点有 $0/1$ 的权值，每条边有边权，问能选出的 $\le W$ 的路径中权值和的最大值。

如果点数小一点那就是【模板】点分治，复杂度 $\log^2$，比较难跑过去。

当然，还可以观察到这也是【模板】树上启发式合并。具体维护方法是，在处理 $k$ 时，维护 $mn_i$ 表示已经处理过的点 $x$ 中 $x-k$ 路径权值为 $i$ 的最小 $d_x$，由于边权为正，所以 $mn_x$ 单调不降，那么每次求只需要二分出最大的合法的 $i$ 更新答案即可。

当然，这个复杂度也是 $\log^2$。但是这个本质上是在做一个重剖，注意到 $mn$ 的最大下标是 $k$ 到叶子的最大权值，是和深度而非子树大小有关的，所以可以直接把重剖换成长剖就是 $1\log$ 的。

另外，这题其实还是【模板】复杂度均摊。因为二分根本是不必要的！每次只要尝试把 $ans$ 增加 $1$（check 是 $O(1)$），不可以就直接 break 掉，$ans$ 最多为 $n$，长剖是线的，所以复杂度就是线的了。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 2e6 + 5;
int buf[N], *f[N], *now = buf, W;
int d[N], mx[N], hson[N], ans; 
bool vis[N]; 
vector <int> p[N];
void dfs0(int k) {
    for (auto i : p[k]) {
        dfs0(i);
        if (mx[i] > mx[hson[k]]) hson[k] = i;
    }
    mx[k] = mx[hson[k]] + vis[k]; 
}
void dfs(int k) {
    if (hson[k]) f[hson[k]] = (now += vis[k]), dfs(hson[k]); 
    if (vis[k]) f[k][0] = min(f[k][0], d[k]); 
    for (auto i : p[k]) {
        if (i == hson[k]) continue;
        f[i] = ++now, dfs(i);
        for (int j = 0; j < mx[i]; j++) 
            while (ans > j && ans - j <= mx[k] && f[k][ans - j - 1] + f[i][j] - 2 * d[k] <= W) ans++;
        for (int j = 0; j < mx[i]; j++)
            f[k][j + vis[k]] = min(f[k][j + vis[k]], f[i][j]);
    }
    while (ans + 1 <= mx[k] && f[k][ans] - d[k] <= W) ans++; 
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    int n; cin >> n >> W; int ts = n; 
    for (int i = 2; i <= n; i++) {
        int fa, L, s; cin >> fa >> L >> s;
        for (int i = 1, sum = 0; i <= s; i++) {
            int x; cin >> x; x -= sum, sum += x; 
            p[fa].push_back(++ts); vis[ts] = true; 
            d[ts] = d[fa] + x; L -= x, fa = ts; 
        }
        p[fa].push_back(i); d[i] = d[fa] + L;
    }
    memset(buf, 0x3f, sizeof(buf));
    dfs0(1), f[1] = now, dfs(1), cout << ans << '\n';
    assert(now - buf < N); 
    return 0; 
}
```
