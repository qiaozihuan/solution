### 思路

二分答案，哈希判断是否合法。

需要快速判断对于一个二分的长度 $mid$，是否满足 $\operatorname{hash}(\{a_i+i\})=\operatorname{hash}(\{b_i\})$ 是否成立。

可以维护几个东西：

- $f_{i,j}$ 表示 $i$ 的 $2^j$ 倍祖先，倍增 LCA 板子。

- $hs_{i,j}$ 表示 $i$ 到 $f_{i,j}$ 路径的哈希值（从下往上），有：

$$hs_{i,j}=hs_{i,j-1}\times P^{2^{j-1}}+hs_{f_{i,j-1},j-1}$$


- $rs_i$ 表示从跟到节点 $i$ 路径的哈希值（从上往下），有：

$$rs_i=rs_{f_{i,0}}\times P+w_i$$

- $adds_i$ 表示 $|a|=i$ 时 $\operatorname{hash}(\{a_j+j\})-\operatorname{hash}(\{a_j\})$，有：

$$adds_{i-1}+P^{i-1}\times i$$

然后 $\operatorname{hash}(\{a_i+i\})$ 就可转化为 $\operatorname{hash}(\{a_i\})+adds_{mid}$，可以快速计算。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m, t, sub, idx, w[500005], d[500005], v[500005], h[500005], ne[500005], f[500005][25];
unsigned long long p[500005], rs[500005], adds[500005], hs[500005][25];
queue<int> q;
void add(int x, int y) {
    v[++idx] = y, ne[idx] = h[x], h[x] = idx;
}
void bfs() {
    q.push(1), d[1] = 1;
    hs[1][0] = rs[1] = w[1];

    while (!q.empty()) {
        int x = q.front();
        q.pop();
        d[x] = d[f[x][0]] + 1;
        rs[x] = rs[f[x][0]] * 131 + w[x];

        for (int i = 1; i <= t; i++) {
            f[x][i] = f[f[x][i - 1]][i - 1];
            hs[x][i] = hs[x][i - 1] * p[1 << i - 1] + hs[f[x][i - 1]][i - 1];
        }

        for (int i = h[x]; ~i; i = ne[i]) {
            int y = v[i];

            if (y != f[x][0])
                f[y][0] = x, q.push(y);
        }
    }
}
int LCA(int x, int y) {
    if (d[x] > d[y])
        swap(x, y);

    for (int i = t; i >= 0; i--)
        if (d[f[y][i]] >= d[x])
            y = f[y][i];

    if (x == y)
        return x;

    for (int i = t; i >= 0; i--)
        if (f[x][i] != f[y][i])
            x = f[x][i], y = f[y][i];

    return f[x][0];
}
int getup(int x, int k) {
    int to = d[x] - k;

    for (int i = t; i >= 0; i--)
        if (d[f[x][i]] >= to)
            x = f[x][i];

    return x;
}
unsigned long long uphash(int x, int k) {
    unsigned long long ret = 0, to = d[x] - k;

    for (int i = t; i >= 0; i--) {
        if (d[f[x][i]] >= to) {
            ret = ret * p[1 << i] + hs[x][i];
            x = f[x][i];
        }
    }

    return ret;
}
unsigned long long roadhash(int x, int y) {
    return rs[x] - rs[f[y][0]] * p[d[x] - d[f[y][0]]];
}
unsigned long long gethash(int x, int y, int lca, int len) {
    unsigned long long ret, dep = d[x] - d[lca] + 1;

    if (len <= dep)
        return roadhash(x, getup(x, len - 1));

    len -= dep;
    ret = roadhash(x, lca);
    y = getup(y, d[y] - d[lca] - len);
    ret = ret + p[dep] * uphash(y, len);
    return ret;
}
int main() {
    memset(h, -1, sizeof h);
    cin >> n >> m >> sub;
    t = log(n) / log(2), p[0] = 1;

    for (int i = 1; i <= n; i++)
        cin >> w[i], hs[i][0] = w[i];

    for (int i = 1; i <= n + m; i++)
        p[i] = p[i - 1] * 131, adds[i] = adds[i - 1] + p[i - 1] * i;

    for (int i = 1, x, y; i < n; i++) {
        cin >> x >> y;
        add(x, y), add(y, x);
    }

    bfs();

    while (m--) {
        int op;
        cin >> op;

        if (op == 1) {
            int x1, y1, x2, y2;
            cin >> x1 >> y1 >> x2 >> y2;
            int lca1 = LCA(x1, y1), lca2 = LCA(x2, y2);
            int l = 1, r = min(d[x1] + d[y1] - d[lca1] - d[f[lca1][0]], d[x2] + d[y2] - d[lca2] - d[f[lca2][0]]), mid,
                ans = 0;

            while (l <= r) {
                mid = l + r >> 1;

                if ((unsigned long long)(gethash(x1, y1, lca1, mid) + adds[mid]) == gethash(x2, y2, lca2, mid))
                    ans = mid, l = mid + 1;
                else
                    r = mid - 1;
            }

            cout << ans << '\n';
        } else {
            int x, wn;
            cin >> x >> wn;
            n++, t = log(n) / log(2);
            add(x, n), f[n][0] = x;
            d[n] = d[x] + 1;
            hs[n][0] = w[n] = wn;
            rs[n] = rs[x] * 131 + w[n];

            for (int i = 1; i <= t; i++) {
                f[n][i] = f[f[n][i - 1]][i - 1];
                hs[n][i] = hs[n][i - 1] * p[1 << i - 1] + hs[f[n][i - 1]][i - 1];
            }
        }
    }

    return 0;
}
```
