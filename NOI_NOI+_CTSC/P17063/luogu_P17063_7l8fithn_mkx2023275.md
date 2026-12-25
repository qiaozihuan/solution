可以考虑分块，把 $1 \sim n$ 分成 $B$ 个块。枚举 $i$ 和 $j$ 两个块，把除了这两个块以外的所有数连成一条链。处理询问时，把 $x$ 和 $y$ 所在的块对应的链尾拿出来，后面再接一条链，把 $x$ 和 $y$ 两个块中不是 $x$ 和 $y$ 的数接链。操作数量是 $O(B^2n + \frac{n^2}{B})$，$B$ 取 $n^{\frac{1}{3}}$ 时为 $O(n^{\frac{5}{3}})$。

考虑降低预处理复杂度。预处理部分考虑分治，分治区间达到一定大小后停止。

设 $solve1(l, r)$ 为 $x$ 和 $y$ 都在 $l \sim r$ 之间的分治部分。

 - $r - l + 1 \le B$，停止分治。
 - $r - l + 1 > B$，取 $mid = \frac{l + r}{2}$。

   1. 对于 $x, y$ 在 $mid$ 同侧的情况，可以递归成 $solve1(l, mid)$ 和 $solve1(mid + 1, r)$ 处理。以递归左面举例，把 $mid + 1 \sim r$ 之间的所有数接到 $solve1(l, r)$ 对应的节点下。
   2. 对于 $x, y$ 在 $mid$ 两侧的情况，可以递归成 $solve2(l, mid, mid + 1, r)$。

设 $solve2(l_1, r_1, l_2, r_2)$ 为 $x$ 在 $l_1 \sim r_1$ 之间，$y$ 在 $l_2 \sim r_2$ 之间的分治部分，我们令 $l1 \sim r1$ 为更长的区间。

取 $mid = \frac{l_1 + r_1}{2}$，则递归为 $solve2(l_1, mid, l_2, r_2)$ 和 $solve2(mid + 1, r_1, l_2, r_2)$。区间较小则停止递归。

假设 $B = 1$，$r_1 - l_1 + 1 = n$，则 $solve2$ 的复杂度

$$T_2(n) = 4T_2(\frac{n}{2}) + O(n) = O(n^2)$$

$solve1$ 的复杂度

$$T_1(n) = 2T_1(\frac{n}{2}) + T_2(n) = O(n^2)$$

$B = \sqrt n$ 时复杂度为 $O(n\sqrt n)$。查询时递归到对应的分治叶子节点，然后在下面接链即可单次 $O(B)$。实测 $B = 300$ 可过。

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
#include <vector>
#include <bitset>
#include <cassert>

using namespace std;

const int N = 30010, B = 300, V = N / B + 1;

int add(int id, int col);

int start;
struct Node
{
    int l, r;
    int lc, rc, midc;
    int node;
}tr[1000010];
struct Node2
{
    int l1, r1, l2, r2;
    int lc, rc;
    int node;
}tr2[1000010];
int idx, idx2;

int dfs2(int l1, int r1, int l2, int r2, int id)
{
    if (r1 - l1 + 1 <= r2 - l2 + 1) swap(l1, l2), swap(r1, r2);
    int u = ++ idx2;
    tr2[u] = {l1, r1, l2, r2, -1, -1, id};
    if (r1 - l1 + 1 <= B) return u;
    int mid = (l1 + r1) / 2;
    int now = id;
    for (int i = mid + 1; i <= r1; i ++ ) now = add(now, i);
    tr2[u].lc = dfs2(l1, mid, l2, r2, now);
    now = id;
    for (int i = l1; i <= mid; i ++ ) now = add(now, i);
    tr2[u].rc = dfs2(mid + 1, r1, l2, r2, now);
    return u;
}

int dfs1(int l, int r, int id)
{
    int u = ++ idx;
    tr[u] = {l, r, -1, -1, -1, id};
    if (r - l + 1 <= B) return u;
    int mid = (l + r) / 2;
    int now = id;
    for (int i = mid + 1; i <= r; i ++ ) now = add(now, i);
    tr[u].lc = dfs1(l, mid, now);
    now = id;
    for (int i = l; i <= mid; i ++ ) now = add(now, i);
    tr[u].rc = dfs1(mid + 1, r, now);
    tr[u].midc = dfs2(l, mid, mid + 1, r, id);
    return u;
}

int query2(int u, int x, int y)
{
    if (tr2[u].lc == -1 && tr2[u].rc == -1)
    {
        int now = tr2[u].node;
        for (int i = tr2[u].l1; i <= tr2[u].r1; i ++ )
            if (i != x && i != y) now = add(now, i);
        for (int i = tr2[u].l2; i <= tr2[u].r2; i ++ )
            if (i != x && i != y) now = add(now, i);
        return now; 
    }
    
    int l1 = tr2[tr2[u].lc].l1, r1 = tr2[tr2[u].lc].r1;
    int l2 = tr2[tr2[u].lc].l2, r2 = tr2[tr2[u].lc].r2;
    if (l1 <= x && x <= r1 && l2 <= y && y <= r2) return query2(tr2[u].lc, x, y);
    if (l2 <= x && x <= r2 && l1 <= y && y <= r1) return query2(tr2[u].lc, x, y);
    return query2(tr2[u].rc, x, y);
}

int query1(int u, int x, int y)
{
    if (tr[u].lc == -1 && tr[u].rc == -1 && tr[u].midc == -1)
    {
        int now = tr[u].node;
        for (int i = tr[u].l; i <= tr[u].r; i ++ )
            if (i != x && i != y) now = add(now, i);
        return now;
    }
    if (y <= tr[tr[u].lc].r) return query1(tr[u].lc, x, y);
    if (x >= tr[tr[u].rc].l) return query1(tr[u].rc, x, y);
    return query2(tr[u].midc, x, y);
}

int solve(int n, int x, int y)
{
    if (start == 0)
    {
        start = 1;
        dfs1(1, n, 1);
    }

    if (x > y) swap(x, y);
    return query1(1, x, y);
}
```
