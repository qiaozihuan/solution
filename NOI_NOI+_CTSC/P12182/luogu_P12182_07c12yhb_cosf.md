我们先转换题意。令 $S$ 表示原始字符串，即 $a_i$ 个 $t_i$ 连起来的结果。令 $s_0 = 0$，且 $\forall i \in [1, n], s_i = s_{i - 1} + a_i$。再令高度函数 $h$：
$$
h_i = \begin{cases}
0 & i = 0\\
h_{i - 1} + 1 & \exists j, i \in (s_{j - 1}, s_j], t_j = \text{'('}\\
h_{i - 1} - 1 & \exists j, i \in (s_{j - 1}, s_j], t_j = \text{')'}\\
\end{cases}
$$
令 $n_0 = s_n$，则 $|S| = n_0$。原题相当于：

> 给定 $l, r$，求一组 $(l', r')$ 使得 $[l', r'] \sub [l, r]$ 且 $h_{l'} = h_{r'} = \min_{i \in [l', r']}h_i$，并且最大化 $r' - l'$。

性质一：最优解必然有一个端点 $\in s$。

证明：考虑反证，令最优解为 $(l', r')$。由合法括号序列性质得字符串 $S_{l'} = \text{'('}, S_{r'} = \text{')'}$。再由 $l'$ 非端点得出 $S_{l' - 1} = S_{l'} = \text{'('}$ 以及 $l' - 1 \ge l$。同理 $S_{r' + 1} = \text{')'}, r' + 1 \le r$，则 $(l' - 1, r' + 1)$ 为更优的解，矛盾。

于是我们可以分类讨论。

如果只有一个端点 $\in s$，不妨设为右端点 $r'$（左端点同理）。跟前面类似，$S_{l' - 1} = S_{l'} = \text{'('}$，即，该合法子串 $(l', r')$ 不可能通过在其左边添加一个合法子串使其变长，这也说明了此时 $l'$ 的唯一性。设 $r' = s_j$，则我们只需要求 $h_{s_{1 \dots j - 1}}$ 中最后的小于 $h_{r'}$ 的一项，设为 $h_{s_i}$，则子串 $(l', r')$ 的长度为 $r' - s_i - h_{r'} + h_{s_i}$，可以贡献给所有 $l \le i\land j \le r$ 的询问。这是一个二维数点问题，可以在 $
O(n\log n)$ 复杂度内解决。

考虑两个端点都 $\in s$ 的情况。我们先钦定右端点为 $s_j$，我们找到最小的 $i$，使得 $(s_i, s_j)$ 合法。这可以对 $l \le i \land j \le r$ 的询问做贡献。我们再钦定左端点 $s_i$，找到最大的 $j$ 使得 $(s_i, s_j)$ 合法。这同样可以给 $l \le i \land j \le r$ 的询问做贡献。这仍然是一个二维数点问题，复杂度 $O(n\log n)$。

这两类并不能涵盖所有两个端点 $\in s$ 的情况。可以证明，唯一可能漏掉的情况是 $h_i, h_j$ 均为 $h_{l\dots r}$ 最小值。这个也好处理，先对每个区间求其最小值，然后离线下求区间当中最小值出现的最左和最右的位置，相减就是其贡献了，复杂度 $O(n\log n)$。线性 RMQ 的话那就是 $O(n)$ 的。

令 $p_j$ 表示上述过程中最大的 $i$，$q_i$ 表示最小的 $j$。则会漏掉的情况，必定是对于某个 $i \in [l, r]$，有 $p_i \lt l, r \lt q_i$。显然有 $h_{s_i}$ 为区间最小值。

当然，如果要求在线的话，用主席树一样可以做到 $O(n\log n)$。

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

#define MAXN 1000006
#define ls (p << 1)
#define rs (p << 1 | 1)

using ll = long long;

int a[MAXN];

ll h[MAXN], s[MAXN], b[MAXN];
int idx;

int n, m;

struct Query
{
    int l, r, i;
} q[MAXN];
ll res[MAXN];

struct Node
{
    int p;
    ll v;
};

vector<Query> qs[MAXN];
vector<Node> qr[MAXN];
vector<int> ps[MAXN];

template <typename Cmp = less<ll>, ll st = 0>
struct SGT
{
    static Cmp cmp;
    struct Tree
    {
        ll m, t;
    } t[MAXN << 2];

    void pushup(int p)
    {
        t[p].m = max(t[ls].m, t[rs].m, cmp);
    }

    void pushdown(int p)
    {
        if (t[p].t != st)
        {
            t[ls].m = max(t[ls].m, t[p].t, cmp);
            t[ls].t = max(t[ls].t, t[p].t, cmp);
            t[rs].m = max(t[rs].m, t[p].t, cmp);
            t[rs].t = max(t[rs].t, t[p].t, cmp);
            t[p].t = st;
        }
    }

    void build(int p, int l, int r)
    {
        t[p] = {st, st};
        if (l == r)
        {
            return;
        }
        int mid = (l + r) >> 1;
        build(ls, l, mid);
        build(rs, mid + 1, r);
    }

    void modi(int p, int l, int r, int q, ll v)
    {
        if (l == r)
        {
            t[p].m = max(t[p].m, v, cmp);
            t[p].t = max(t[p].t, v, cmp);
            return;
        }
        pushdown(p);
        int mid = (l + r) >> 1;
        if (mid >= q)
        {
            modi(ls, l, mid, q, v);
        }
        else
        {
            modi(rs, mid + 1, r, q, v);
        }
        pushup(p);
    }

    ll query(int p, int l, int r, int ql, int qr)
    {
        if (ql <= l && r <= qr)
        {
            return t[p].m;
        }
        pushdown(p);
        int mid = (l + r) >> 1;
        ll res = st;
        if (mid >= ql)
        {
            res = max(res, query(ls, l, mid, ql, qr), cmp);
        }
        if (mid < qr)
        {
            res = max(res, query(rs, mid + 1, r, ql, qr), cmp);
        }
        return res;
    }
};

SGT t1;
SGT<greater<ll>, MAXN> t2;

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
        s[i] = s[i - 1] + a[i];
    }
    for (int i = 1; i <= n; i++)
    {
        char ch;
        cin >> ch;
        if (ch == '(')
        {
            h[i] = h[i - 1] + a[i];
        }
        else
        {
            h[i] = h[i - 1] - a[i];
        }
        b[i + 1] = h[i];
    }
    for (int i = 1; i <= m; i++)
    {
        cin >> q[i].l >> q[i].r;
        q[i].l--;
        q[i].i = i;
    }
    sort(q + 1, q + m + 1, [](Query a, Query b)
         { return a.r < b.r; });
    // part 1 & 2: 2d counting
    vector<int> st;
    st.push_back(0);
    for (int i = 1; i <= n; i++)
    {
        // h[has] >= h[cur] => pop
        while (!st.empty() && h[st.end()[-1]] >= h[i])
        {
            st.pop_back();
        }
        if (!st.empty())
        {
            int cur = st.end()[-1];
            qr[i].push_back({cur, s[i] - s[cur] - h[i] + h[cur]});
        }
        st.push_back(i);
    }
    st.clear();
    st.push_back(0);
    for (int i = 1; i <= n; i++)
    {
        // h[las] > h[cur] => pop
        while (!st.empty() && h[st.end()[-1]] > h[i])
        {
            st.pop_back();
        }
        if (!st.empty() && h[st.end()[-1]] == h[i])
        {
            int cur = st.end()[-1];
            qr[i].push_back({cur, s[i] - s[cur]});
        }
        else
        {
            st.push_back(i);
        }
    }
    st.clear();
    st.push_back(n);
    for (int i = n - 1; ~i; i--)
    {
        // h[las] > h[cur] => pop
        while (!st.empty() && h[st.end()[-1]] >= h[i])
        {
            st.pop_back();
        }
        if (!st.empty())
        {
            int cur = st.end()[-1];
            qr[cur].push_back({i, s[cur] - s[i] - h[i] + h[cur]});
        }
        st.push_back(i);
    }
    st.clear();
    st.push_back(n);
    for (int i = n - 1; ~i; i--)
    {
        // h[las] > h[cur] => pop
        while (!st.empty() && h[st.end()[-1]] > h[i])
        {
            st.pop_back();
        }
        if (!st.empty() && h[st.end()[-1]] == h[i])
        {
            int cur = st.end()[-1];
            qr[cur].push_back({i, s[cur] - s[i] - h[i] + h[cur]});
        }
        else
        {
            st.push_back(i);
        }
    }
    t1.build(1, 0, n);
    int p = 1;
    for (int i = 0; i <= n; i++)
    {
        for (auto [l, v] : qr[i])
        {
            t1.modi(1, 0, n, l, v);
        }
        while (p <= m && q[p].r == i)
        {
            res[q[p].i] = max(res[q[p].i], t1.query(1, 0, n, q[p].l, i));
            p++;
        }
    }
    // part 3: bs on vector & sgt
    sort(b + 1, b + n + 2);
    idx = unique(b + 1, b + n + 2) - b - 1;
    t2.build(1, 0, n);
    for (int i = 0; i <= n; i++)
    {
        h[i] = lower_bound(b + 1, b + idx + 1, h[i]) - b;
        ps[h[i]].push_back(i);
        t2.modi(1, 0, n, i, h[i]);
    }
    for (int i = 1; i <= m; i++)
    {
        auto [l, r, j] = q[i];
        int m = t2.query(1, 0, n, l, r);
        int fi = *lower_bound(ps[m].begin(), ps[m].end(), l);
        int la = *lower_bound(ps[m].rbegin(), ps[m].rend(), r, greater<int>());
        res[j] = max(res[j], s[la] - s[fi]);
    }
    // output
    for (int i = 1; i <= m; i++)
    {
        cout << res[i] << endl;
    }
    return 0;
}
```
