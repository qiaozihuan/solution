来一篇树状数组的题解。

询问是求一个区间的子区间，使得某个数不再存在。因此，我们可以把答案视为三种之一：

1. 对于某数 $c$，存在相邻出现的两个位置 $l \le c_i \lt c_{i + 1} \le r$，区间长度为 $c_{i + 1} - c_i - 1$。
2. 对于某数 $c$，存在相邻出现的两个位置 $c_i \lt l \le c_{i + 1} \le r$，区间长度为 $c_{i + 1} - l$。
3. 对于某数 $c$，存在相邻出现的两个位置 $l \le c_i \le r \lt c_{i + 1}$，区间长度为 $r - c_i$。

三种均可以使用树状数组扫描线。

对于第一种，我们从右往左扫。我们维护一个树状数组 $t_k$，表示“以 $k$ 为右端点的左边完整存在的 $c_i \lt c_{i + 1}$ 的最长长度”，这个数组可以随着扫的端点而更新。具体而言，假设扫到了 $l$，那么我们就把 $nxt_{a_l} - l - 1$ 插入到 $nxt_{a_l}$ 的位置，其中 $nxt_c$ 表示当前 $c$ 颜色最左的出现位置。那么，对于一个询问 $[l, r]$，我们在扫到 $l$ 时用 $t_r$ 更新答案。

对于第二种，我们从左往右扫。注意，这个时候我们只关心某个数在 $l$ 右边第一次出现的位置，因此我们维护一个树状数组 $t_k$ 表示“上一次出现在 $l$ 左边的数并且这一次在 $k$ 左边的最右位置”，那么，我们用 $t_r - l$ 更新询问。并且，我们用 $nxt_{a_l}$ 来更新 $t_{nxt_{a_l}}$。注意，如果某种颜色更新的结果 $\lt l$ 并且成为了 $t_r$，那么做差后小于 $0$，显然不会被更到答案里。

对于第三种，和第二种同理。不过要重新排序。

因此就做完了。关同步流之后两秒，快读一秒。

```cpp
#include <algorithm>
#include <iostream>
#include <array>
using namespace std;

#define MAXN 2000006
#define lowbit(x) ((x) & -(x))

using tii = array<int, 3>;

int n, m;

int a[MAXN];

int t[MAXN];

void add(int p, int x)
{
    while (p <= n)
    {
        t[p] = max(t[p], x);
        p += lowbit(p);
    }
}

int query(int p)
{
    int res = - n - 1;
    while (p)
    {
        res = max(res, t[p]);
        p -= lowbit(p);
    }
    return res;
}

tii q[MAXN];

int las[MAXN];
int nxt[MAXN];
int res[MAXN];

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
    }
    for (int i = 1; i <= m; i++)
    {
        cin >> q[i][0] >> q[i][1];
        q[i][2] = i;
    }
    sort(q + 1, q + m + 1);
    for (int i = 1; i <= n; i++)
    {
        las[i] = n + 1;
    }
    int r = m;
    for (int i = n; i; i--)
    {
        if (las[a[i]] != n + 1)
        {
            add(las[a[i]], las[a[i]] - i - 1);
        }
        nxt[i] = las[a[i]];
        las[a[i]] = i;
        while (r && q[r][0] == i)
        {
            res[q[r][2]] = max(res[q[r][2]], query(q[r][1]));
            r--;
        }
    }
    for (int i = 1; i <= n; i++)
    {
        t[i] = 0;
    }
    for (int i = 1; i <= n; i++)
    {
        if (las[i] != n + 1)
        {
            add(las[i], las[i]);
        }
        las[i] = 0;
    }
    r = 1;
    for (int i = 1; i <= n; i++)
    {
        while (r <= m && q[r][0] == i)
        {
            res[q[r][2]] = max(res[q[r][2]], query(q[r][1]) - i);
            r++;
        }
        if (nxt[i] != n + 1)
        {
            add(nxt[i], nxt[i]);
        }
        nxt[i] = las[a[i]];
        las[a[i]] = i;
    }
    for (int i = 1; i <= n; i++)
    {
        t[i] = - n - 1;
    }
    for (int i = 1; i <= n; i++)
    {
        if (las[i] != 0)
        {
            add(n - las[i] + 1, -las[i]);
        }
    }
    r = m;
    sort(q + 1, q + m + 1, [] (tii a, tii b) { return a[1] < b[1]; });
    for (int i = n; i; i--)
    {
        while (r && q[r][1] == i)
        {
            res[q[r][2]] = max(res[q[r][2]], i + query(n - q[r][0] + 1));
        }
        if (nxt[i] != 0)
        {
            add(n - nxt[i] + 1, -nxt[i]);
        }
    }
    for (int i = 1; i <= m; i++)
    {
        cout << res[i] << endl;
    }
    return 0;
}
```
