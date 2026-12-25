先考虑二分答案。

然后考虑 `check` 怎么写，可以发现若已经确定了答案，会有多个学生选课的冲突关系。\
考虑使用 2-SAT，先用 $x$ 表示学生 $x$ 选择除了一开始的老师之外的第一个老师，$x + n$ 为第二个，由于任意两个人必有可能选同样的老师，于是易知建模方法。

:::info[具体地]
- 若 $a_x = a_y$，则 $x$ 选前面的 $y$ 就只能选后面的，反过来也同理，即连 $x \to y + n$，$y \to x + n$，$x + n \to y$，$y + n \to x$。
- 若 $a_x = 0$，$a_y = 1$，则他们不能都选第三个老师，即 $x + n \to y$，$y + n \to x$。
- 若 $a_x = 0$，$a_y = 2$，则他们不能都选第二个老师，即 $x \to y$，$y + n \to x + n$。
- 其他的自己推吧，还是挺好推的（。
:::

最后判断是否存在 $x \in [1, n]$ 使得 $x$ 和 $x + n$ 在同一个强连通分量即可。

时间复杂度 $O(n ^ 2 \log n)$。

:::success[Code]{open}
```cpp
#include <iostream>
using namespace std;

constexpr int MAXN = 1005;

int dfn[MAXN << 1], low[MAXN << 1], dfn_cnt, head[MAXN << 1], tot, a[MAXN], n, t[MAXN][MAXN], bel[MAXN << 1], SCC;
struct node {int to, nxt;} edge[MAXN * MAXN << 1];
bool in[MAXN << 1];

struct Stack {
    int a[MAXN << 1], tail = 0;
    inline void push(int x) {a[++tail] = x;}
    inline void pop() {--tail;}
    inline int top() {return a[tail];}
} st;

inline void tarjan(int u) {
    dfn[u] = low[u] = ++dfn_cnt, st.push(u), in[u] = true;

    for (register int i = head[u]; i; i = edge[i].nxt) {
        int v = edge[i].to;
        if (!dfn[v]) tarjan(v), low[u] = min(low[u], low[v]);
        else if (in[v]) low[u] = min(low[u], dfn[v]);
    }

    if (low[u] == dfn[u]) {
        ++SCC;

        while (1 + 1 != 3) {
            int x = st.top();
            st.pop(), in[x] = false, bel[x] = SCC;
            if (x == u) break;
        }
    }
}

inline bool check(int k) {
    for (register int i = 1; i <= n << 1; ++i) dfn[i] = head[i] = 0;
    tot = dfn_cnt = SCC = 0;
    auto add_edge = [](int u, int v) {edge[++tot] = {v, head[u]}, head[u] = tot;};

    for (register int i = 1; i <= n; ++i) {
        for (register int j = k + 1; j < n; ++j) {
            int d = t[i][j];
            if (a[i] == 0) {
                if (a[d] == 0) add_edge(i, d + n), add_edge(d, i + n), add_edge(i + n, d), add_edge(d + n, i);
                else if (a[d] == 1) add_edge(i + n, d), add_edge(d + n, i);
                else add_edge(i, d), add_edge(d + n, i + n);
            } else if (a[i] == 1) {
                if (a[d] == 0) add_edge(i + n, d), add_edge(d + n, i);
                else if (a[d] == 1) add_edge(i, d + n), add_edge(d, i + n), add_edge(i + n, d), add_edge(d + n, i);
                else add_edge(i, d + n), add_edge(d, i + n);
            } else {
                if (a[d] == 0) add_edge(i + n, d + n), add_edge(d, i);
                else if (a[d] == 1) add_edge(i, d + n), add_edge(d, i + n);
                else add_edge(i, d + n), add_edge(d, i + n), add_edge(i + n, d), add_edge(d + n, i);
            }
        }
    }

    for (register int i = 1; i <= n << 1; ++i) if (!dfn[i]) tarjan(i);
    for (register int i = 1; i <= n; ++i) if (bel[i] == bel[i + n]) return false;
    return true;
}

int main() {
    ios :: sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n;
    for (register int i = 1; i <= n; ++i) {
        cin >> a[i];
        for (register int j = 1; j < n; ++j) cin >> t[i][j];
    }
    int l = 1, r = n - 1, ans;
    #define mid (l + r >> 1)
    while (l <= r) {
        if (check(mid)) ans = mid, r = mid - 1;
        else l = mid + 1;
    }
    cout << ans;
    return 0;
}
```
:::
