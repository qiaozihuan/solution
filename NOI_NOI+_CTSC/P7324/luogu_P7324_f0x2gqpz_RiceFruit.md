[更好的阅读体验](https://www.cnblogs.com/ricefruit/articles/18519338)

[Problem Link](https://www.luogu.com.cn/problem/P7324)

首先可以建出表达式树，然后考虑 $n=1$ 的时候怎么做，离散化之后直接射 $f_{i,j}$ 表示树上 $i$ 这个节点的值为 $j$ 的方案树就做完了。

但是现在值很多，但 $m$ 只有 $10$，所以相对于某一个数的大小关系只有 $2^m$ 次方种，于是枚举一个状态 $s\in [0,2^m)$。记 $x$ 表示 $s$ 中所有为 $1$ 的位的权值最小值。当 $s$ 的第 $j$ 位为 $1$ 则说明开始的时候 $j$ 的权值 $\geq x$ 的权值，否则 $<x$ 的权值，然后设 $f_{i,0/1}$ 表示到了第 $i$ 个点，当前权值 $<$ 或 $\geq x$ 的权值的方案数，这个转移非常好转移，直接枚举左右儿子的状态即可，然后对于每一位，从大到小枚举这一列的值，通过上面的预处理可以得到最终权值大于等于 $i$ 的方案数，差分计算贡献即可，复杂度 $\Theta(n\cdot2^m+nm\log m)$。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 50050, M = 10, mod = 1e9 + 7;
int n, m, l, nd, top, ans;
int a[M][N], pp[N], st[N], ls[N], rs[N], f[N][2], g[1 << M], id[M], o[M];
char ch[N], val[N];
void Add(int &x, int y) {
    x += y;
    if (x >= mod) x -= mod;
}
int build(int l, int r) {
    int s = ++nd;
    while (pp[l] == r) ++l, --r;
    if (l == r) return val[s] = ch[l] - '0', s;
    int mid = r;
    for (int i = pp[r] ? pp[r] : (r + 1) - 1; i >= l; --i) if (ch[i] == '<' || ch[i] == '>' || ch[i] == '?') {
        mid = i;
        break;
    }
    ls[s] = build(l, mid - 1), rs[s] = build(mid + 1, r), val[s] = ch[mid];
    return s;
}
void dp(int u, int st) { // 0 <, 1 >=
    f[u][0] = f[u][1] = 0;
    if (val[u] < 10) {
        if (st >> val[u] & 1) f[u][1] = 1;
        else f[u][0] = 1;
        return;
    }
    dp(ls[u], st), dp(rs[u], st);
    for (int i = 0, j = 0, x = 0; x < 4; ++x, i = x / 2, j = x % 2) {
        if (val[u] != '>') Add(f[u][min(i, j)], 1ll * f[ls[u]][i] * f[rs[u]][j] % mod);
        if (val[u] != '<') Add(f[u][max(i, j)], 1ll * f[ls[u]][i] * f[rs[u]][j] % mod);
    }
    return;
}
int main() {
    scanf("%d%d", &n, &m);
    for (int i = 0; i < m; ++i) {
        id[i] = i;
        for (int j = 1; j <= n; ++j) scanf("%d", &a[i][j]);
    }
    scanf("%s", ch + 1), l = strlen(ch + 1);
    for (int i = 1; i <= l; ++i)
        if (ch[i] == '(') st[++top] = i;
        else if (ch[i] == ')') pp[st[top]] = i, pp[i] = st[top], --top;
    build(1, l);
    for (int s = 0; s < (1 << m); ++s) dp(1, s), g[s] = f[1][1];
    for (int i = 1; i <= n; ++i) {
        sort(id, id + m, [=](int x, int y) -> int{return a[x][i] > a[y][i];});
        for (int j = 0, s = 0; j < m; ++j) s |= 1 << id[j], o[j] = g[s];
        for (int j = m - 1; j >= 1; --j) o[j] = (o[j] + mod - o[j - 1]) % mod;
        for (int j = 0; j < m; ++j) Add(ans, 1ll * a[id[j]][i] * o[j] % mod);
    }
    printf("%d\n", ans);
    return 0;
}
```
