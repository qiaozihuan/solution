数据范围提示题。

看一眼数据范围，发现是个 DAG 并且只能从编号小的往编号大的走。

绝对值之差的范围也提示了状压。

考虑记 $f_{u, s}$ 表示两个点中编号较小的点为 $u$，且此时从 $u$ 往后 $l$ 个点的状态（是否经过）为 $s$。

此时发现另一个点 $v$ 就是编号最大被经过的点。

于是直接转移就可以了。

注意维护的 $s$ 是维护几位，包不包括 $u$ 当前这一位，避免枚举错误。

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;
const int INF = 1e9;
int n, m, l, a[5005];
int f[5005][1 << 13], mp[5005][5005];
vector <int> E[5005];
int high(int s) {
    for (int i = l; i >= 0; i--)
        if ((s >> i) & 1)
            return i;
}
int main() {
    scanf("%d%d%d", &n, &m, &l);
    for (int i = 1; i <= n; i++)
        scanf("%d", &a[i]);
    for (int i = 1, u, v; i <= m; i++)
        scanf("%d%d", &u, &v), E[u].push_back(v), mp[u][v] = true;
    memset(f, -1, sizeof(f));
    f[1][1] = 0;
    for (int u = 1; u <= n; u++) {
        for (int s = 1; s < (1 << l + 1); s += 2) {
            if (f[u][s] == -1)
                continue;
            int v = u + high(s);
            // v 往后走
            for (auto to : E[v]) {
                if (mp[u][to])
                    f[to][1] = max(f[to][1], f[u][s] + a[to]);
                    // 两个同时往后走，此时因为不存在比 u，v 编号大的点被经过，所以新的状态 s 即为 1
                if (to - u > l)
                    continue;
                f[u][s | (1 << to - u)] = max(f[u][s | (1 << to - u)], f[u][s] + a[to]);
            }
            // u 往后走
            for (auto to : E[u]) {
                if (to - v > l)
                    continue;
                if (to > v) {
                    int nxt = (s >> (v - u)) | (1 << to - v);
                    f[v][nxt] = max(f[v][nxt], f[u][s] + (((s >> to - u) & 1) ? 0 : a[to]));
                }
                else {
                    int nxt = (s >> (to - u)) | 1;
                    f[to][nxt] = max(f[to][nxt], f[u][s] + (((s >> to - u) & 1) ? 0 : a[to]));
                }
            }
        }
    }
    printf("%d\n", f[n][1]);
    return 0;
}
```
