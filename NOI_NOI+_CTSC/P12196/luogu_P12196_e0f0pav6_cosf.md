假设只有一个最长的区间。如果有多个，则可以任选一个。可以发现，如果我们解锁一个区间，则可以将它移到最长区间内部。因此，解锁可以视为删除该区间。

于是先考虑忽略最长区间的 dp。设 $\mathit{df}_{i, j}$ 表示从左往右 dp，上一个未被区间覆盖的点为 $i$，有 $j$ 个未覆盖点的最小花费，则容易列出 $\mathit{df}_{i, j} = \min_{l \lt i} \mathit{df}_{l, j - 1} + w_{l, i}$，其中 $w_{l, i}$ 表示所有左端点在 $(l, i]$，右端点在 $[i, w]$ 的 $c$ 值之和。

显然这可以用线段树维护。具体的，对每个 $j$ 维护 $\mathit{df}_{?, j}$ 的区间 $\min$，并且支持单点修改（把当前值加入）、区间加即可（修改 $w$）。则这一部分复杂度为 $O(n^2\log n)$。

考虑加入最长区间。记 $\mathit{dpf}_{i, j} = \min_{l \le i} \mathit{df}_{l, j}$（即前缀 $\min$），然后倒着做一边 $\mathit{dpb}$。当最长区间覆盖 $[l, r]$ 时，我们只需枚举 $l$ 左侧有几个未覆盖的点，再二分出右边的数量即可。复杂度仍然是 $O(n^2\log n)$。

```cpp

#define MAXN 2005

template <typename T>
constexpr T INF = numeric_limits<T>::max() >> 4;

template <typename T>
inline T &chkmin(T &a, T b);

template <typename T>
inline T &chkmax(T &a, T b);

using ll = long long;

int h, w;

ll k;

struct Seg
{
    int l, r;
    ll c;
} v[MAXN];
vector<int> ss[MAXN], se[MAXN];

ll dpf[MAXN][MAXN], dpb[MAXN][MAXN];

struct SegTree
{
    struct Tree
    {
        ll m, t;
    } t[MAXN << 2];

    void build(int p, int l, int r, ll v);

    void add(int p, int l, int r, int ql, int qr, ll v);

    void assign(int p, int l, int r, int q, ll v);

    ll query(int p, int l, int r, int ql, int qr);
} t[MAXN];

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> h >> w >> k;
    for (int i = 1; i <= h; i++)
    {
        cin >> v[i].l >> v[i].r >> v[i].c;
    }
    sort(v + 1, v + h + 1, [] (Seg &a, Seg &b) {
        if (a.r - a.l == b.r - b.l)
        {
            return a.c > b.c;
        }
        return a.r - a.l > b.r - b.l;
    });
    memset(dpf, 0x3f, sizeof(dpf));
    memset(dpb, 0x3f, sizeof(dpb));
    // forward
    dpf[0][0] = 0;
    for (int i = 2; i <= h; i++)
    {
        ss[v[i].l].push_back(i);
        se[v[i].r + 1].push_back(i);
    }
    for (int i = 0; i < w; i++)
    {
        t[i].build(1, 0, w, INF<ll>);
    }
    t[0].assign(1, 0, w, 0, 0);
    for (int i = 1; i <= w; i++)
    {
        for (int p : ss[i])
        {
            for (int j = 0; j < w; j++)
            {
                t[j].add(1, 0, w, 0, i - 1, v[p].c);
            }
        }
        for (int p : se[i])
        {
            for (int j = 0; j < w; j++)
            {
                t[j].add(1, 0, w, 0, v[p].l - 1, -v[p].c);
            }
        }
        for (int j = 1; j <= w; j++)
        {
            dpf[i][j] = t[j - 1].query(1, 0, w, 0, i - 1);
            if (j < w)
            {
                t[j].assign(1, 0, w, i, dpf[i][j]);
            }
            chkmin(dpf[i][j], dpf[i - 1][j]);
        }
        dpf[i][0] = 0;
    }
    // backward
    dpb[w + 1][0] = 0;
    for (int i = 1; i <= w + 1; i++)
    {
        ss[i].clear();
        se[i].clear();
    }
    for (int i = 2; i <= h; i++)
    {
        ss[v[i].r].push_back(i);
        se[v[i].l - 1].push_back(i);
    }
    for (int i = 0; i < w; i++)
    {
        t[i].build(1, 1, w + 1, INF<ll>);
    }
    t[0].assign(1, 1, w + 1, w + 1, 0);
    for (int i = w; i; i--)
    {
        for (int p : ss[i])
        {
            for (int j = 0; j < w; j++)
            {
                t[j].add(1, 1, w + 1, i + 1, w + 1, v[p].c);
            }
        }
        for (int p : se[i])
        {
            for (int j = 0; j < w; j++)
            {
                t[j].add(1, 1, w + 1, v[p].r + 1, w + 1, -v[p].c);
            }
        }
        for (int j = 1; j <= w; j++)
        {
            dpb[i][j] = t[j - 1].query(1, 1, w + 1, i + 1, w + 1);
            if (j < w)
            {
                t[j].assign(1, 1, w + 1, i, dpb[i][j]);
            }
            chkmin(dpb[i][j], dpb[i + 1][j]);
        }
        dpb[i][0] = 0;
    }

    int res = 0;
    for (int l = 1, r = v[1].r - v[1].l + 1; r <= w; l++, r++)
    {
        ll c = l == v[1].l ? 0 : v[1].c;
        for (int j = 0; j < l; j++)
        {
            if (dpf[l - 1][j] + c <= k)
            {
                chkmax(res, j + int(upper_bound(dpb[r + 1], dpb[r + 1] + (w - r + 1), k - dpf[l - 1][j] - c) - dpb[r + 1] - 1));
            }
        }
    }
    cout << res << endl;
    return 0;
}
```
