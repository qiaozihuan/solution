# [洛谷 P6122](https://www.luogu.com.cn/problem/P6122)

首先考虑如何建出费用流的图。

我们考虑将每一只鼹鼠看作一个流量，则对于第 $i$ 只鼹鼠，$s$ 向 $p_i$ 连一条流量为 $1$，费用为 $0$ 的边。

同样的，对于每一个洞 $i$，$i$ 向 $t$ 连一条流量为 $c_i$，费用为 $0$ 的边。

对于原本树上的每一条边，可以有无数的鼹鼠走过，所以连流量为正无穷，费用为 $1$ 的双向边。

这样建出图后，原题的要求就是每次增广一条路径，求最小费用。

但是很显然不能做，所以考虑模拟费用流。

具体而言，我们每次加入一个鼹鼠后，肯定是往距离这个点最近且有食物的点走。

考虑如何维护这个最近的点。

由于是一颗完全二叉树，所以深度只有 $\log n$。可以考虑每次暴力枚举 LCA 来找最近的点。

也就是说，对于每一个点 $i$，我们维护一个 $i$ 子树内距离 $i$ 最近的有食物的点 $id_i$ 以及距离 $f_i$。

找到这个点后，就逐条更新路径上的边的边权和流量即可，同时更新 $f, id$ 的值。

其中，由于更改了整条路径，所以 LCA 到根节点的 $f, id$ 也需要更新。

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;

const int N = 4e5 + 10, INF = 1e9;

int n, m, s, t, c[N], cnt[N], f[N], id[N];
ll ans;

void update(int x) {
    f[x] = min({(!c[x]) * INF, f[x * 2] + (cnt[x * 2] >= 0 ? 1 : -1), f[x * 2 + 1] + (cnt[x * 2 + 1] >= 0 ? 1 : -1)});
    if (f[x] == (!c[x]) * INF) id[x] = x;
    else if (f[x] == f[x * 2] + (cnt[x * 2] >= 0 ? 1 : -1)) id[x] = id[x * 2];
    else id[x] = id[x * 2 + 1];
}

void dfs(int x) {
    if (x > n) return ;
    dfs(x * 2), dfs(x * 2 + 1), update(x);
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0);
    cin >> n >> m;
    for (int i = 1; i <= n; i++) cin >> c[i];
    fill(f + 1, f + 4 * n + 1, 2 * INF), dfs(1);
    while (m--) {
        int pos; cin >> pos;
        int lca = pos, dis = 0, mmin = 2 * n, Lca = 0, to = 0;
        while (lca) {
            if (f[lca] + dis < mmin) {
                mmin = f[lca] + dis, to = id[lca], Lca = lca;
            }
            dis += cnt[lca] <= 0 ? 1 : -1, lca /= 2;
        }
        ans += mmin, c[to]--;
        while (pos != Lca) cnt[pos]--, update(pos), pos /= 2;
        while (to != Lca) cnt[to]++, update(to), to /= 2;
        while (Lca) update(Lca), Lca /= 2;
        cout << ans << ' ';
    }
    return 0;
}
```
