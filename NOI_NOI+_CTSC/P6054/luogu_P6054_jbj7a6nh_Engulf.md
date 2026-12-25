相似题目：[P3227 [HNOI2013] 切糕](https://www.luogu.com.cn/problem/P3227)

首先，选手 $i$ 作答第 $j$ 套题的期望 $E_{i, j}$ 是固定的，可以轻松计算得出，具体地，分别计算做错第 $x(x \in [1, p])$ 道题的期望得分（显然，其中 $x=1$ 时的期望得分为 $0$）和全部正确的得分相加。

另外，为了简化式子，令第 $p+1$ 的得分为 $0$，$f_{i, j, p + 1} = 0$，即，在第 $p + 1$ 题强制结算。

$$E_{i, j} = \sum\limits_{k = 2}^{p + 1}\left(\prod\limits_{l = 1}^{k-1}f_{i,j,l}\right)\left(1-f_{i, j, p}\right)\sum_{t = 1}\limits^{k-1}c_t$$

现在，问题变成，$n$ 个变量 $x_i$，分别可以取 $1 \sim m$ 中的一个整数，取值 $j$ 有相应的代价 $E_{i, j}$，更有 $y$ 个限制，每个限制形如 $(i, j, k)$，即要求 $x_i - x_j \ge k$。

类似切糕地，不妨用割来描述这个问题。

- 把每个变量 $x_i$ 拆成 $m + 1$ 个点 $a_{i, j}$，连边 $a_{i, j - 1}\to a_{i, j}$，容量为 $E_{i, j}$，割掉这条边表示变量 $x_i=j$。

- 连边源点 $s \to a_{i, 0}$，容量为 $+\infty$，表示不能割掉这条边，因为没有意义。

- 连边每个 $a_{i, m}\to t$，容量为 $+\infty$，表示不能割掉这条边，因为没有意义。

- 为了限制每个变量的那条链上能且仅能割掉一条边，有一个通用的做法，连边每个 $a_{i, j} \to a_{i, j - 1}$，容量为 $+\infty$。这相当于限制了，如果点 $a_{i, j} \in S$，那么 $a_{i, j - 1} \in S$，同时若 $a_{i, j} \in T$，那么 $a_{i, j + 1} \in T$。这相当于限制了链的一个前缀都属于 $S$，剩下的都属于 $T$，这也就相当于限制了每条链上能且仅能割掉一条边。

- 为了限制 $x_i - x_j \ge k$，移项得 $x_i \ge x_j + k$，假设 $x_j$ 的取值为 $t$，即割掉了 $a_{j, t - 1}\to a_{j, t}$ 这条边，那么 $a_{j, t - 1}\in S, a_{j, t}\in T$。现在，我们希望 $x_i \ge x_j+k$，即 $x_i$ 那条链只割点 $a_{i, t - 1 + k}$ 后的边，那我们只需要强制让 $a_{i, t-1+k}$ 也 $\in S$ 即可，方式就是连 $a_{j, t - 1}\to a_{i, t - 1 + k}$，容量为 $+\infty$，又因为上面限制了，若 $a_{i, t}\in S$，则 $a_{i, t - 1}\in S$，这样一来，我们就保证了 $x_i$ 那条链只割点 $a_{i, t - 1 + k}$ 后的边。

求上述网络的最小割即是答案，数值上与网络最大流相等。

注意 $y$ 很大，限制很多，流量太大会导致多次增广超时，发现流量已超过设置的最大值跳出即可。

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using pii = pair<int, int>;

#ifdef ONLINE_JUDGE
#define debug(...) 0
#else
#define debug(...) fprintf(stderr, __VA_ARGS__), fflush(stderr)
#endif

const int kN = 85, N = kN * (kN + 1), M = kN * kN * kN + kN * kN + 5 * kN;
const double inf = 2e9;
const double eps = 1e-6;

inline bool equal(double a, double b) {return abs(a - b) < eps;}

int n, m, p, y;
int s, t;
int c[kN];

inline int id(int i, int j) {return j * n + i;}

double f[kN][kN][kN];

struct edge {
    int to, nxt;
    double w;
} e[M << 1];
int cur[N], head[N], ecnt = 1;
void add(int u, int v, double w) {
    e[++ecnt] = {v, head[u], w}, head[u] = ecnt;
    e[++ecnt] = {u, head[v], 0}, head[v] = ecnt;
}

int dep[N];

bool bfs() {
    memset(dep, 0, sizeof dep);
    memcpy(cur, head, sizeof head);
    dep[s] = 1;
    queue<int> q;
    q.push(s);
    while (!q.empty()) {
        int u = q.front(); q.pop();
        for (int i = head[u]; i; i = e[i].nxt) {
            int v = e[i].to;
            if (!equal(e[i].w, 0) && !dep[v]) {
                dep[v] = dep[u] + 1;
                q.push(v);
            }
        }
    }
    return dep[t];
}

double dfs(int u, double in) {
    if (u == t) return in;
    double out = 0;
    for (int i = cur[u]; i && !equal(in, 0); i = e[i].nxt) {
        int v = e[i].to;
        cur[u] = i;
        if (!equal(e[i].w, 0) && dep[v] == dep[u] + 1) {
            double fl = dfs(v, min(in, e[i].w));
            e[i].w -= fl, e[i ^ 1].w += fl;
            in -= fl, out += fl;
        }
    }
    if (equal(out, 0)) dep[u] = 0;
    return out;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int tt;
    cin >> tt;
    while (tt--) {
        memset(head, 0, sizeof head), ecnt = 1;
        cin >> n >> m >> p >> y;
        for (int i = 1; i <= p; i++) cin >> c[i], c[i] += c[i - 1];

        for (int j = 1; j <= m; j++)
            for (int i = 1; i <= n; i++)
                for (int k = 1; k <= p; k++)
                    cin >> f[i][j][k];

        s = 0, t = n * (m + 1) + 1;
        for (int i = 1; i <= n; i++) {
            add(s, id(i, 0), inf);
            for (int j = 1; j <= m; j++) {
                double prob = 1, exp = 0;
                for (int k = 1; k <= p; k++) {
                    exp += prob * (1 - f[i][j][k]) * c[k - 1];
                    // debug("exp += (1 - %.4lf) * %d\n", prob, c[k - 1]);
                    prob *= f[i][j][k];
                }
                exp += prob * c[p];
                // debug("exp += %.4lf * %d\n", prob, c[p]);
                // debug("E(the %d-th person do the %d-th set of the problems) = %.4lf\n\n", i, j, exp);
                add(id(i, j - 1), id(i, j), exp);
                add(id(i, j), id(i, j - 1), inf);
            }
            add(id(i, m), t, inf);
        }

        while (y--) {
            int i, j, k;
            cin >> i >> j >> k;
            for (int x = 1; x <= m; x++)
                if (x - k >= 0 && x - k <= m)
                    add(id(j, x - k), id(i, x), inf);
        }

        double maxflow = 0;
        while (bfs()) {
            maxflow += dfs(s, inf);
            if (maxflow >= inf) break;
        }

        cout << fixed << setprecision(4);
        if (maxflow >= inf) cout << "-1\n";
        else cout << maxflow << "\n";
    }
    return 0;
}
```
