**这是一篇不使用差分约束的 $\mathcal{O}(n^2)$ 题解。**

## 思路

首先，砝码相等这个条件很容易处理，只需要将相等的砝码缩成一个就行。

将缩成的砝码之间的大小关系，从小的向大的连边，建成一个有向图。

设点 $v$ 入度为 $in_v$，出度为 $out_v$，重量为 $w_v$。

当点 $v$ 满足 $in_v > 0$ 且 $out_v > 0$ 时，$w_v = 2$。（为什么？）

当一条边 $\left<u,v\right>$ 满足 $w_v = 2$ 时，$w_u = 1$。

当一条边 $\left<u,v\right>$ 满足 $w_u = 2$ 时，$w_v = 3$。

称 $w$ 不确定的点为**不确定点**。

不确定点 $v$ 可以分为 $3$ 类：

- $in_v = 0$ 且 $out_v \neq 0$
- $in_v \neq 0$ 且 $out_v = 0$
- $in_v = out_v = 0$

称这 $3$ 类点分别为 $12$ 类点，$23$ 类点和 $13$ 类点。

显然 $12$ 类点的 $w$ 不能取 $3$，$23$ 类点的 $w$ 不能取 $1$。称这两个限制为**自然限制**。

**引理：任意 $2$ 个不确定点的 $w$ 值之和可能取的值为只考虑自然限制时 $w$ 值之和可能取的值。**

证明：

- 当两个点不相邻时，可以把其他 $12$ 点置为 $1$，$23$ 点置为 $3$，使这两个点之间没有任何除自然限制外的限制，所以结论成立。
- 当两个点相邻时，只能是一个 $12$ 点朝一个 $23$ 点连边，此时只考虑自然限制时 $w$ 值之和的取值范围为 $\left\{3,4,5\right\}$。此时可以通过两个点分别取 $1,2 \ | \ 1,3 \ | \ 2,3$ 的方法凑出所有值。

结论得证。$\Box$

## 做法

先确定所有 $w$ 值能确定的点。

然后，枚举可能的 $w_A$ 和 $w_B$。当 $A$ 和 $B$ 重量限制相等时 $w_A$ 必须 $=w_B$，需要特判。

接下来，确定剩下的 $w$ 值能确定的点。

最后，枚举一对砝码，判断是否满足条件即可。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

char C[55][55];
int w[55], nw[55], r[55], ind[55], oud[55], c[55][55];
bool g[55][55]; // true: <
vector<int> e[55];

void dfs(int u, int c) {
    r[u] = c;
    for (int v : e[u]) {
        if (!r[v]) {
            dfs(v, c);
        }
    }
}

int main() {
    int n, a, b;
    cin >> n >> a >> b;
    for (int i = 1; i <= n; i ++) w[i] = 13;
    for (int i = 1; i <= n; i ++) {
        for (int j = 1; j <= n; j ++) {
            cin >> C[i][j];
            if (C[i][j] == '=') {
                e[i].push_back(j);
                e[j].push_back(i);
            }
        }
    }
    for (int i = 1; i <= n; i ++) {
        if (!r[i]) {
            dfs(i, i);
        }
    }
    int ra = r[a], rb = r[b];
    for (int i = 1; i <= n; i ++) {
        for (int j = 1; j <= n; j ++) {
            if ((C[i][j] == '-' || C[j][i] == '+') && !g[r[i]][r[j]]) {
                g[r[i]][r[j]] = true;
                ++ ind[r[j]];
                ++ oud[r[i]];
            }
        }
    }
    for (int i = 1; i <= n; i ++) {
        if (ind[i] && oud[i]) {
            w[i] = 22;
        } else if (ind[i]) {
            w[i] = 23;
        } else if (oud[i]) {
            w[i] = 12;
        }
    }
    for (int i = 1; i <= n; i ++) {
        for (int j = 1; j <= n; j ++) {
            if (g[i][j]) {
                if (w[i] == 22) w[j] = 33;
                if (w[j] == 22) w[i] = 11;
            }
        }
    }
    for (int wa = 1; wa <= 3; wa ++) {
        if (w[ra] / 10 > wa || wa > w[ra] % 10) continue;
        for (int wb = 1; wb <= 3; wb ++) {
            if (w[rb] / 10 > wb || wb > w[rb] % 10) continue;
            if (ra == rb && wa != wb) continue;
            for (int i = 1; i <= n; i ++) nw[i] = w[i];
            nw[ra] = wa * 11; nw[rb] = wb * 11;
            for (int i = 1; i <= n; i ++) {
                for (int j = 1; j <= n; j ++) {
                    if (g[i][j]) {
                        if (nw[i] == 22) nw[j] = 33;
                        if (nw[j] == 22) nw[i] = 11;
                    }
                }
            }
            for (int i = 1; i <= n; i ++) {
                for (int j = i + 1; j <= n; j ++) {
                    if (i == a || i == b || j == a || j == b) continue;
                    int L = nw[r[i]] / 10 + nw[r[j]] / 10, R = nw[r[i]] % 10 + nw[r[j]] % 10, res = -1;
                    if (wa + wb < L) res = 3;
                    else if (L == wa + wb && wa + wb == R) res = 2;
                    else if (wa + wb > R) res = 1;
                    if (!c[i][j]) c[i][j] = res;
                    else if (c[i][j] != res) c[i][j] = -1;
                }
            }
        }
    }
    int cnt[3] = {0, 0, 0};
    for (int i = 1; i <= n; i ++) {
        for (int j = i + 1; j <= n; j ++) {
            if (c[i][j] > 0) {
                ++ cnt[c[i][j] - 1];
            }
        }
    }
    cout << cnt[0] << ' ' << cnt[1] << ' ' << cnt[2] << '\n';
}
```
