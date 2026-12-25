# 题解：P9594 「Daily OI Round 1」Memory

## 思路

题面已经非常简洁了。注意到，最后选出的线段必然构成**若干个同色连通块**。

考虑离散化后在坐标轴上从左到右扫描，设 $f_i$ 表示以坐标 $i$ 作为某个连通块的右边界时，前面所有连通块能获得的最大权值和。由此可以写出转移方程：

$$
f_i = \max(f_{i-1}, f_{j-1} + val_{j,i}) \quad (1 \le j \le i)
$$

其中 $val_{j,i}$ 表示在区间 $[j, i]$ 内，同色线段能提供的最大权值和。

该转移暴力枚举 $i, j$ 的时间复杂度为 $O(m^2)$，考虑优化。注意到 $val$ 只与颜色和右端点有关，我们可以为每种颜色开一棵动态开点线段树。线段树中的叶子节点保存的值为：**历史最优解 $f_{j-1}$ + 当前连通块的收益（区间和）**。令线段树维护区间最大值，则根节点的值就是当前颜色的最大收益。

扫描时，若扫到一个右端点，则考虑该线段 $(l, r, c, w)$，其可以为颜色 $c$ 的区间 $[1, l]$ 都增加 $w$ 的收益。在区间 $[1, l]$ 都加上 $w$，并更新全局最大值 $f$。

若扫到一个左端点，则说明可以从该位置开启一个新连通块。该连通块的基础收益为历史最优解 $f$，我们只需要在 $f$ 大于当前位置最优解时，将位置 $l$ 的收益设为 $f$ 就好。


## AC 代码

```cpp
#include <iostream>
#include <set>
#include <algorithm>
#include <unordered_map>
using namespace std;

const int N = 2e5 + 10;
int m, tot, f;
struct node { int l, r, c, w; } bian1[N], bian2[N];
set<int> p;
unordered_map<int, int> root;
bool cmp1(node x, node y) { return x.l < y.l; }
bool cmp2(node x, node y) { return x.r < y.r; }

struct node1 { int l, r, son1, son2, v = 0, lzy = 0; };
node1 tr[30 * N];

void pushup(int u)
{ tr[u].v = max(tr[tr[u].son1].v, tr[tr[u].son2].v); }

void makeson(int u, int op)
{
    int l = tr[u].l, r = tr[u].r, mid = l + r >> 1;
    if(op == 1) 
        tr[u].son1 = ++tot, tr[tot] = {l, mid};
    else tr[u].son2 = ++tot, tr[tot] = {mid + 1, r};
}

void pushdown(int u)
{
    if(!tr[u].son1) makeson(u, 1);
    if(!tr[u].son2) makeson(u, 2);
    if(!tr[u].lzy) return ;
    node1 &son1 = tr[tr[u].son1], &son2 = tr[tr[u].son2];
    son1.v += tr[u].lzy;
    son2.v += tr[u].lzy;
    son1.lzy += tr[u].lzy, son2.lzy += tr[u].lzy;
    tr[u].lzy = 0;
}

void modify(int u, int l, int r, int v)
{
    if(u <= 0) return ;
    if(l <= tr[u].l && tr[u].r <= r) 
        tr[u].v += v, tr[u].lzy += v;
    else
    {
        pushdown(u);
        int mid = tr[u].l + tr[u].r >> 1;
        if(l <= mid) modify(tr[u].son1, l, r, v);
        if(r > mid) modify(tr[u].son2, l, r, v);
        pushup(u);
    }
}

int query(int u, int l, int r)
{
    if(u <= 0) return 0;
    if(l <= tr[u].l && tr[u].r <= r)
        return tr[u].v;
    pushdown(u);
    int mid = tr[u].l + tr[u].r >> 1, res = 0;
    if(l <= mid) res = query(tr[u].son1, l, r);
    if(r > mid) res = max(res, query(tr[u].son2, l, r));
    return res;
}

int main()
{
    cin >> m;
    int ll, rr, cc, ww;
    for(int i = 1; i <= m; i++) 
        cin >> ll >> rr >> cc >> ww,
        bian1[i] = {ll, rr, cc, ww},
        bian2[i] = {ll, rr, cc, ww},
        p.insert(ll),
        p.insert(rr);
    sort(bian1 + 1, bian1 + 1 + m, cmp1);
    sort(bian2 + 1, bian2 + 1 + m, cmp2);

    int now1 = 1, now2 = 1;
    for(auto it : p)
    {
        while(now1 <= m && bian1[now1].l == it)
        {
            node b = bian1[now1];
            now1++;
            if(!root[b.c]) 
                root[b.c] = ++tot, tr[tot] = {1, 1000000000};
            int v = query(root[b.c], b.l, b.l);
            if(f > v) modify(root[b.c], b.l, b.l, f - v);
        }
        while(now2 <= m && bian2[now2].r == it)
        {
            node b = bian2[now2];
            now2++;
            if(!root[b.c]) root[b.c] = ++tot, tr[tot] = {1, 1000000000};
            modify(root[b.c], 1, b.l, b.w);
            f = max(f, tr[root[b.c]].v);
        }
    }
    cout << f;
}
```
