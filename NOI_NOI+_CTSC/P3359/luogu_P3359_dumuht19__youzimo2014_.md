有一道双倍经验：[这个](https://www.luogu.com.cn/problem/P8047)，而且难度居然不一样（

依次删边十分困难，我们可以倒着加边。

考虑带权并查集，维护 $x$ 到根的距离，那么加边的时候两个根的距离 $\delta = val_x \oplus val_y \oplus w$，因为要先从 $x$ 的根到达 $x$，再从 $x$ 到达 $y$，最后从 $y$ 到达 $y$ 的根。

合并的时候，我们直接统计两个连通块之间的合法路径了。

用 map 维护每一个连通块中每一种 $val$ 的数量，可以暴力枚举小集合中的每一种 $val$ 值记作 $v$ 并查询 $v \oplus \delta$ 的数量相乘，最后再统计进入答案即可。

需要注意的是合并的距离使用 $\delta$ 而不是 $w$，合并 map 的时候也可以暴力。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

using ll = long long;

const int N = 1e5 + 5;
struct Edge {
    int u, v, w;
} e[N];

int n;
int od[N];
int fa[N], siz[N], val[N];
ll ans[N], an;

unordered_map<int, ll> mp[N];
// 以 mp[tx][val] 表示以 tx 为根的子树内，与 tx 路径上权值异或和为 val 的节点数量。

void init() {
    for (int i = 1; i <= n; i++) {
        fa[i] = i;
        mp[i][0] = 1;
        siz[i] = 1;
        val[i] = 0;
    }
}
int find(int x) {
    if (fa[x] == x) return x;
    int res = find(fa[x]);
    val[x] ^= val[fa[x]];
    return fa[x] = res;
}
void merge(int x, int y, int w) {
    int tx = find(x), ty = find(y);
    if (tx == ty) return;
    if (siz[tx] > siz[ty]) {
        swap(tx, ty);
        swap(x, y);
    }
    int delta = val[x] ^ val[y] ^ w;
    // 两个根之间的距离
    fa[tx] = ty;
    val[tx] = delta;
    siz[ty] += siz[tx];
    // 修改信息

    for (auto p : mp[tx]) { // 计算多出来的数量
        int v = p.first;
        ll cntn = p.second;
        if (mp[ty].count(v ^ delta)) {
            an += cntn * mp[ty][v ^ delta];
        }
    }
    for (auto p : mp[tx]) { // 合并 map
        mp[ty][p.first ^ delta] += p.second;
    }
    mp[tx].clear(); // 不清空应该也可以，可以自行尝试
}

signed main() {
    cin >> n;
    for (int i = 1; i < n; i++) {
        cin >> e[i].u >> e[i].v >> e[i].w;
    }
    init();
    for (int i = 1; i < n; i++) {
        cin >> od[i];
    }
    for (int i = n - 1; i >= 1; i--) {
        merge(e[od[i]].u, e[od[i]].v, e[od[i]].w);
        ans[i] = an;
    }
    for (int i = 1; i <= n; i++) {
        cout << ans[i] << endl;
    }
    return 0;
}
```
