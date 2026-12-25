这题感觉好难想为什么那么多人场切。

## 思路

发现就是建个图连边判奇环，我只会黑白染色判奇环，但是其实可以使用拓展域并查集，听着很高级，但只是将一条 $u$ 到 $v$ 的连边变为了 $u \to v + n, v \to u + n$，最后判一下 $i, i + n$ 是否在同一连通块即可。

到这你已经会 $1 \sim 8$ 了，$9$ 其实是很有启发性的，看到 $n \le 10^5$ 的数据范围你可能会想分块。

然后你按照分块的思路，考虑构造一个块内相互可达的块长，发现为 $\frac{r}{2}$ 是很优的。块内有 $\ge 3$ 个点显然不用处理，块内有 $<3$ 个点就暴力连边。当然对于所有点暴力连边是不可行的，考虑一个点与那些点暴力连边，发现只有上下左右各 $r$ 距离才要连边，如下图：

[![peCSFqe.png](https://s41.ax1x.com/2026/03/05/peCSFqe.png)](https://imgchr.com/i/peCSFqe)

发现只有 $25$ 个，考虑怎么卡这个东西，肯定是在红色块放 $\mathcal{O}(n)$ 个点，但蓝色块中最多只能有 $2$ 个点，所以最劣时间复杂度 $\mathcal{O}(50n)$

## 代码

请注意如果你使用 `map`，那么暴力连边时需要使用 `count` 函数判断块内是否为空，直接访问会加入一个 $0$ 导致空间爆炸。
```cpp
#include <bits/stdc++.h>
#define int long long
#define ull unsigned long long
#define pii pair<int, int>
#define st first
#define nd second
using namespace std;
const int N = 1e5 + 7;
int n, r, len, x[N], y[N], fa[2 * N];
map<pii, vector<int>> mp;
int find(int x) {
    if (fa[x] == x)
        return x;
    return fa[x] = find(fa[x]);
}
void merge(int a, int b) {
    int x = find(a), y = find(b);
    if (x == y)
        return;
    fa[x] = y;
}
bool check(int i, int j) {return (x[i] - x[j]) * (x[i] - x[j]) + (y[i] - y[j]) * (y[i] - y[j]) <= r * r;}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);

    cin >> n >> r;
    len = (r + 1) / 2;
    for (int i = 1; i <= n; i ++) {
        cin >> x[i] >> y[i];
        mp[{x[i] / len, y[i] / len}].push_back(i);
    }
    for (int i = 1; i <= 2 * n; i ++)
        fa[i] = i;
    for (int i = 1; i <= n; i ++) {
        if (mp[{x[i] / len, y[i] / len}].size() >= 3) { 
            merge(i, i + n);
            continue;
        }
        for (int j = x[i] / len - 2; j <= x[i] / len + 2; j ++)
            for (int k = y[i] / len - 2; k <= y[i] / len + 2; k ++)
                if (mp.count({j, k}))
                    for (int v : mp[{j, k}])
                        if (i != v && check(i, v))
                            merge(i, v + n), merge(i + n, v);
    }
    for (int i = 1; i <= n; i ++)
        cout << (find(i) == find(i + n));
    return 0;
}
```
