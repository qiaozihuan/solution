题解区很多精妙的做法，但思维难度略高。这里提供一个大力出奇迹的方法。

我们定义原来的点是圆点，原来的边是方点，那么新的树将会是方点之间的连边。

根据类似 Tarjan 算法的分析思路，我们可以得到一个圆点周围的方点之间的连边必定会形成一条链。这条链的两个终点我们称为端点。不难发现从关键方点出发的任意路径，第一次进入一个圆点对应的方点组成的集合时所在方点，必定是一个端点。这样，如果两个圆点之间不是端点与端点相连，那么关键方点必定不在以端点相连的那一半树中。

通过这一个性质，我们可以在新树的形态固定时得到关键方点只可能处于一条两端为叶子的链中。也即，两个可能的关键方点必定处于一条链上。

现在考虑统计答案。首先每个节点 $u (\text{deg}_{u} > 1)$ 都会对答案造成 $(\text{deg}_{u} - 2)!$ 的贡献，表示除了端点之外的点连边的方案数。现在只需要确定两个端点即可。

如果只有一个关键方点，那么一个端点已经确定了。剩下的可以随便选，故方案数为 $\text{deg}_{u} - 1$。

但如果有多个关键方点，我们需要考虑去重。比较套路的想法是，我们可以考虑对每种树的形态，把它分配给所有可能的关键方点中优先级最高的（虽然大多数题解都是直接容斥）。

一种好写的优先级是 dfs 序。然后我们可以使用换根 dp，处理出每个儿子的方案数。具体分为两类：其所在的链会连接到比接下来会连接到的关键方点优先级更高的关键方点与其所在的链没有连接到关键方点或连接到的关键方点必定比接下来会连接到的关键方点优先级低。转移的时候只需要考虑另一个端点在哪里就可以了。具体的，非端点需要乘上一二类方案的和，而另一个端点则需要分类讨论需要乘什么。

统计答案的时候将关键边两边的 dp 结果（第二类）相乘后相加即可。时间复杂度 $O(n)$。

思维简单，但代码很长（不知道算不算最长写法）：

```c++
#include <bits/stdc++.h>

namespace MINE {

const int maxn = 1e5;
const int mod = 1e9 + 7;
int fac[maxn + 5];
int n, k;
int head[maxn + 5], nxt[maxn * 2 + 5], to[maxn * 2 + 5], ecnt;
int deg[maxn + 5];
bool imp[maxn * 2 + 5];

void add(int u, int v) {
    ++ ecnt;
    nxt[ecnt] = head[u];
    to[ecnt] = v;
    head[u] = ecnt;
    return;
}

int A(int aa, int bb) {
    return aa + bb >= mod ? aa + bb - mod : aa + bb;
}

int M(int aa, int bb) {
    return 1ll * aa * bb % mod;
}

int f[2][maxn + 5];
int tmp[maxn + 5];
void dfs0(int u, int fa) {
    if(deg[u] == 1 && u != 1) {
        f[0][u] = 0;
        f[1][u] = 1;
        return;
    }

    f[0][u] = f[1][u] = 0;
    for(int e = head[u]; e; e = nxt[e]) {
        if(to[e] == fa) {
            continue;
        }

        dfs0(to[e], u);
    }

    int i = 0;
    for(int e = head[u]; e; e = nxt[e]) {
        if(to[e] == fa) {
            continue;
        }

        ++ i;
        tmp[i] = A(f[0][to[e]], f[1][to[e]]);
    }

    tmp[u == 1 ? deg[u] + 1 : deg[u]] = 1;
    for(i = deg[u] - 1; i >= 1; -- i) {
        tmp[i] = M(tmp[i], tmp[i + 1]);
    }

    i = 0;
    int res = 1;
    for(int e = head[u]; e; e = nxt[e]) {
        if(to[e] == fa) {
            continue;
        }

        ++ i;
        if(imp[e]) {
            f[0][u] = A(f[0][u], tmp[1]);
        } else {
            f[0][u] = A(f[0][u], M(M(res, tmp[i + 1]), f[0][to[e]]));
            f[1][u] = A(f[1][u], M(M(res, tmp[i + 1]), f[1][to[e]]));
        }
        res = M(res, A(f[0][to[e]], f[1][to[e]]));
    }

    return;
}

int ans, hh0[maxn * 2 + 5], hh1[maxn * 2 + 5];
void dfs1(int u, int fa, int g0, int g1, int *h0, int *h1, bool im) {
    if(deg[u] == 1 && u != 1) {
        return;
    }

    int i = 0;
    for(int e = head[u]; e; e = nxt[e]) {
        if(to[e] == fa) {
            continue;
        }

        ++ i;
        tmp[i] = A(f[0][to[e]], f[1][to[e]]);
    }

    tmp[u == 1 ? deg[u] + 1 : deg[u]] = 1;
    for(i = deg[u] - 1; i >= 1; -- i) {
        tmp[i] = M(tmp[i], tmp[i + 1]);
    }

    i = 0;
    int res = 1, sum0 = 0, sum1 = 0;
    for(int e = head[u]; e; e = nxt[e]) {
        if(to[e] == fa) {
            continue;
        }

        ++ i;
        h0[i - 1] = h1[i - 1] = 0;
        if(u != 1) {
            if(im) {
                h0[i - 1] = A(h0[i - 1], M(M(res, tmp[i + 1]), A(g0, g1)));
            } else {
                h0[i - 1] = A(h0[i - 1], M(M(res, tmp[i + 1]), g0));
                h1[i - 1] = A(h1[i - 1], M(M(res, tmp[i + 1]), g1));
            }
        }
        h0[i - 1] = A(h0[i - 1], M(M(sum0, tmp[i + 1]), A(g0, g1)));
        h1[i - 1] = A(h1[i - 1], M(M(sum1, tmp[i + 1]), A(g0, g1)));
        h1[i - 1] = A(h1[i - 1], M(u == 1 ? deg[u] - i : deg[u] - i - 1, M(M(res, tmp[i + 1]), A(g0, g1))));
        if(u == 1 && deg[u] == 1) {
            h1[i - 1] = 1;
        }

        if(imp[e]) {
            ans = A(ans, M(A(f[0][to[e]], f[1][to[e]]), h1[i - 1]));
            sum0 = A(M(sum0, A(f[0][to[e]], f[1][to[e]])), M(res, A(f[0][to[e]], f[1][to[e]])));
            sum1 = M(sum1, A(f[0][to[e]], f[1][to[e]]));
        } else {
            sum0 = A(M(sum0, A(f[0][to[e]], f[1][to[e]])), M(res, f[0][to[e]]));
            sum1 = A(M(sum1, A(f[0][to[e]], f[1][to[e]])), M(res, f[1][to[e]]));
        }

        res = M(res, A(f[0][to[e]], f[1][to[e]]));
    }

    i = 0;
    for(int e = head[u]; e; e = nxt[e]) {
        if(to[e] == fa) {
            continue;
        }

        ++ i;
        dfs1(to[e], u, h0[i - 1], h1[i - 1], u == 1 ? h0 + deg[u] : h0 + deg[u] - 1, u == 1 ? h1 + deg[u] : h1 + deg[u] - 1, imp[e]);
    }

    return;
}

void solve() {
    scanf("%d%d", &n, &k);

    ecnt = 0;
    memset(head, 0, sizeof(head));
    memset(deg, 0, sizeof(deg));
    for(int i = 1; i < n; ++ i) {
        int u, v;
        scanf("%d%d", &u, &v);
        add(u, v);
        add(v, u);
        ++ deg[u]; ++ deg[v];
    }

    memset(imp, false, sizeof(imp));
    for(int i = 1; i <= k; ++ i) {
        int id;
        scanf("%d", &id);
        imp[id * 2 - 1] = imp[id * 2] = true;
    }

    dfs0(1, 0);
    ans = 0;
    dfs1(1, 0, 0, 1, hh0, hh1, true);

    for(int i = 1; i <= n; ++ i) {
        if(deg[i] > 1) {
            ans = M(ans, fac[deg[i] - 2]);
        }
    }

    printf("%d\n", ans);
    return;
}

void main() {
    fac[0] = 1;
    for(int i = 1; i <= maxn; ++ i) {
        fac[i] = M(fac[i - 1], i);
    }

    int c, t;
    scanf("%d%d", &c, &t);
    while(t --) {
        solve();
    }
    return;
}

}//namespace MINE

int main() {
    MINE::main();
    return 0;
}
```
