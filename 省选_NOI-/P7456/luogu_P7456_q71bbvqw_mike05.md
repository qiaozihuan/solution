## 题目大意
有一个字符串 $s$ 和 $L$ 个字符串 $t_{1,2 \dots L}$。

求至少要多少个 $t$ 中的字符串才可以拼成 $s$，可以重合。

## 做法

首先，我们可以发现：对于第 $i$ 个位置，假如有一个集合 $S$ 满足 $S$ 内每一个元素 $S_x$ 到 $i$ 都可以从 $t$ 中找到**完全**相同的字符串。我们发现我们可以就选择 $S$ 中最小的元素，这样构成的答案一定不劣。

我们可以用 ACAM 来处理每一个 $t$ 并且求出 $s$ 每一个位置上最长在 $t$ 中出现过的后缀长度，记为 $pre_i$。

我们考虑用 dp 来做这道题。

我们记 $f_i$ 表示 $s$ 中从 $1$ 到 $i$ 至少需要多少个 $t$ 中的字符串来表达。初始化定义 $f_0 = 0$。

$$
f_i = \begin{cases} \min\limits_{j = i- pre_i}^{i - 1}f_j+1,pre_i \neq 0\\\inf ,pre_i = 0\end{cases}
$$

可以使用线段树维护。需要维护区间最小值，并且支持单点修改。

```cpp
const int N = 3e5 + 10, inf = 1e9;
int n, T;
char str[N], s[N];
int q[N], ne[N], tag[N], pre[N], f[N];
struct acam
{
    int tr[N][26], idx;
    void insert()
    {
        int p = 0, u = strlen(str);
        for (int i = 0; str[i]; i ++ )
        {
            int t = str[i] - 'a';
            if (!tr[p][t]) tr[p][t] = ++ idx;
            p = tr[p][t];
        }
        tag[p] = max(tag[p], u);
    }
    void build()
    {
        int hh = 0, tt = -1;
        for (int i = 0; i < 26; i ++ )
            if (tr[0][i]) q[ ++ tt] = tr[0][i];
        while (hh <= tt)
        {
            int t = q[hh ++ ];
            for (int i = 0; i < 26; i ++ )
            {
                int p = tr[t][i];
                if (!p) tr[t][i] = tr[ne[t]][i];
                else
                {
                    ne[p] = tr[ne[t]][i];
                    q[ ++ tt] = p;
                }
            }
            tag[t] = max(tag[t], tag[ne[t]]);
        }
    }
}acam;
struct Node
{
    int l, r, mn;
};
struct SEGTree
{
    Node tr[N << 2];
    #define ls (u << 1)
    #define rs (u << 1 | 1)
    void pushup(int u) { tr[u].mn = min(tr[ls].mn, tr[rs].mn); }
    void build(int u, int l, int r)
    {
        tr[u] = {l, r, inf};
        if (l == r) return;
        int mid = (l + r) >> 1;
        build(ls, l, mid); build(rs, mid + 1, r);
    }
    void modify(int u, int p, int x)
    {
        if (tr[u].l == tr[u].r) return tr[u].mn = min(tr[u].mn, x), void();
        int mid = (tr[u].l + tr[u].r) >> 1;
        if (p <= mid) modify(ls, p, x);
        else modify(rs,p, x);
        pushup(u);
    }
    int query(int u, int l, int r)
    {
        if (l <= tr[u].l && r >= tr[u].r) return tr[u].mn;
        int mid = (tr[u].l + tr[u].r) >> 1, res = inf;
        if (l <= mid) res = min(res, query(ls, l, r));
        if (r > mid) res = min(res, query(rs, l, r));
        return res;
    }
}seg;
int main()
{
    cin >> T >> (s + 1); n = strlen(s + 1);
    while (T -- )
    {
        cin >> str;
        acam.insert();
    }
    acam.build();
    int p = 0;
    for (int i = 1; i <= n; i ++ ) pre[i] = tag[p = acam.tr[p][s[i] - 'a']];
    seg.build(1, 1, n + 1); seg.modify(1, 1, 0);
    for (int i = 1; i <= n; i ++ )
    {
        if (pre[i] != 0)
        {
            int l = i - pre[i] + 1, r = i;
            f[i] = seg.query(1, l, r) + 1;
            f[i] = min(f[i], inf);
            if (f[i] != inf) seg.modify(1, i + 1, f[i]);
        }
        else f[i] = inf;
    }
    if (f[n] == inf) f[n] = -1;
    cout << f[n] << "\n";
    return 0;
}
```
