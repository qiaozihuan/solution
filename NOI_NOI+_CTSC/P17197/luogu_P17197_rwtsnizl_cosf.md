先看全局查询。对序列建大根笛卡尔树，可以发现每次操作相当于在保留左右链不动的前提下，删除所有的叶子。因此每个点被删除的时间之和它的子树深度有关。

对于区间问题，可以发现区间内每个点只要不是左/右链上的点，其子树深度和完整序列中的子树深度是一样的，我们可以将这个深度 $d_i$ 先预处理出来。查询就变成问区间内有几个 $d_i \le t$。

然后要删除左右链的影响。设 $\mathit{lx}_i, \mathit{rx}_i$ 为 $a_i$ 左右第一个比它大的数。显然区间的左右端点都在左右链上，所以直接在 $\mathit{lx}, \mathit{rx}$ 上倍增找到分界点即可。

复杂度一个 $\log$。

:::success[[Code](https://www.luogu.com.cn/record/297085953)]{open}

```cpp line-numbers
#include <iostream>
#include <vector>
using namespace std;

#define MAXN 200005
#define MAXL 19

int n, q;

int a[MAXN];
int lx[MAXN], rx[MAXN];
int ls[MAXN], rs[MAXN];
int dl[MAXN], dr[MAXN];
int dep[MAXN];
int fl[MAXL][MAXN], fr[MAXL][MAXN];

void dfs(int p)
{
    dep[p] = 1;
    if (ls[p])
    {
        dfs(ls[p]);
        dep[p] = max(dep[p], dep[ls[p]] + 1);
    }
    if (rs[p])
    {
        dfs(rs[p]);
        dep[p] = max(dep[p], dep[rs[p]] + 1);
    }
}

struct SegTree
{
    struct Tree
    {
        int s;
        int ls, rs;
    } t[MAXN << 5];
    int rt[MAXN], idx = 0;

    void pushup(int p)
    {
        t[p].s = t[t[p].ls].s + t[t[p].rs].s;
    }

    int add(int s, int l, int r, int q)
    {
        int p = ++idx;
        t[p] = t[s];
        if (l == r)
        {
            t[p].s++;
            return p;
        }
        int mid = (l + r) >> 1;
        if (mid >= q)
        {
            t[p].ls = add(t[p].ls, l, mid, q);
        }
        else
        {
            t[p].rs = add(t[p].rs, mid + 1, r, q);
        }
        pushup(p);
        return p;
    }

    int query(int p, int s, int l, int r, int ql, int qr)
    {
        if (!p) // is p == 0 then s == 0
        {
            return 0;
        }
        if (ql <= l && r <= qr)
        {
            return t[p].s - t[s].s;
        }
        int mid = (l + r) >> 1;
        int res = 0;
        if (mid >= ql)
        {
            res += query(t[p].ls, t[s].ls, l, mid, ql, qr);
        }
        if (mid < qr)
        {
            res += query(t[p].rs, t[s].rs, mid + 1, r, ql, qr);
        }
        return res;
    }
} t;

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> q;
    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
    }
    a[0] = n + 1;
    a[n + 1] = n + 2;
    vector<int> stk{0};
    for (int i = 1; i <= n; i++)
    {
        while (!stk.empty() && a[stk.back()] < a[i])
        {
            stk.pop_back();
        }
        lx[i] = stk.back();
        dl[i] = dl[lx[i]] + 1;
        fl[0][i] = lx[i];
        for (int j = 1; j < MAXL; j++)
        {
            fl[j][i] = fl[j - 1][fl[j - 1][i]];
        }
        stk.push_back(i);
    }
    for (int j = 0; j < MAXL; j++)
    {
        fr[j][n + 1] = n + 1;
    }
    stk = {n + 1};
    for (int i = n; i; i--)
    {
        while (!stk.empty() && a[stk.back()] < a[i])
        {
            stk.pop_back();
        }
        rx[i] = stk.back();
        dr[i] = dr[rx[i]] + 1;
        fr[0][i] = rx[i];
        for (int j = 1; j < MAXL; j++)
        {
            fr[j][i] = fr[j - 1][fr[j - 1][i]];
        }
        stk.push_back(i);
    }
    for (int i = 1; i <= n; i++)
    {
        if (a[rx[i]] > a[lx[i]])
        {
            rs[lx[i]] = i;
        }
        else
        {
            ls[rx[i]] = i;
        }
    }
    dfs(rs[0]);
    for (int i = 1; i <= n; i++)
    {
        t.rt[i] = t.add(t.rt[i - 1], 1, n, dep[i]);
    }
    while (q--)
    {
        int l, r, c;
        cin >> l >> r >> c;
        int bv = t.query(t.rt[r], t.rt[l - 1], 1, n, 1, c);
        int p = l;
        for (int i = MAXL - 1; ~i; i--)
        {
            if (fr[i][p] <= r && dep[fr[i][p]] <= c)
            {
                p = fr[i][p];
            }
        }
        if (dep[p] <= c)
        {
            bv -= dr[l] - dr[p] + 1;
        }
        for (int i = MAXL - 1; ~i; i--)
        {
            if (lx[fl[i][p]] >= l && dep[fl[i][p]] <= c)
            {
                p = fl[i][p];
            }
        }
        if (dep[p] <= c && lx[p] >= l)
        {
            bv -= dl[r] - dl[p] + 1;
        }
        cout << (r - l + 1) - bv << '\n';
    }
    return 0;
}
```

:::
