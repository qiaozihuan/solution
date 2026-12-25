唐题。约定 $\operatorname{mex}$  的定义域为正整数集合。


正难则反，考虑什么样的区间怎么分 $\operatorname{mex}$ 都相同。

考虑一个区间 $[l,r]$ 不妨设 $k=l$ 那么这个 $\operatorname{mex}$ 要么为 $1$ 要么为 $2$。

+ 为 $1$ 的就是整个区间元素均不为 $1$。

+ 为 $2$ 的就是整个区间两端点都是 $1$ 且中间的元素不包含 $2$。

于是直接上线段树维护，维护最长前缀和后缀不包含 $1$ 长度，不包含 $2$ 长度，前后缀能做为左端点或右端点的 $1$ 的数量。子树合并是平凡的。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define int ll
#define ls rt << 1
#define rs rt << 1 | 1
const int N = 1e6 + 7;
struct node
{
    int pre1, suf1, ans1; // 无1
    int ans2, pre2, suf2, pre_1, suf_1;
} tr[N << 2];
int n, q, a[N];
inline void pushup(int rt, int l, int r)
{
    int mid = (l + r) / 2;
    tr[rt].ans1 = tr[ls].ans1 + tr[rs].ans1 + tr[ls].suf1 * tr[rs].pre1;
    if (tr[ls].pre1 == mid - l + 1)
        tr[rt].pre1 = tr[ls].pre1 + tr[rs].pre1;
    else
        tr[rt].pre1 = tr[ls].pre1;
    if (tr[rs].suf1 == r - mid)
        tr[rt].suf1 = tr[rs].suf1 + tr[ls].suf1;
    else
        tr[rt].suf1 = tr[rs].suf1;
    tr[rt].ans2 = tr[ls].ans2 + tr[rs].ans2 + tr[ls].suf_1 * tr[rs].pre_1;
    if (tr[ls].pre2 == mid - l + 1)
        tr[rt].pre2 = tr[ls].pre2 + tr[rs].pre2, tr[rt].pre_1 = tr[ls].pre_1 + tr[rs].pre_1;
    else
        tr[rt].pre2 = tr[ls].pre2, tr[rt].pre_1 = tr[ls].pre_1;
    if (tr[rs].suf2 == r - mid)
        tr[rt].suf2 = tr[rs].suf2 + tr[ls].suf2, tr[rt].suf_1 = tr[ls].suf_1 + tr[rs].suf_1;
    else
        tr[rt].suf2 = tr[rs].suf2, tr[rt].suf_1 = tr[rs].suf_1;
}
inline void build(int l, int r, int rt)
{
    if (l == r)
    {
        tr[rt].ans1 = 0;
        tr[rt].ans2 = 0;
        if (a[l] != 1)
        {
            tr[rt].pre1 = tr[rt].suf1 = 1;
        }
        if (a[l] != 2)
        {
            tr[rt].pre2 = tr[rt].suf2 = 1;
            if (a[l] == 1)
                tr[rt].pre_1 = tr[rt].suf_1 = 1;
        }
        return;
    }
    int mid = (l + r) / 2;
    build(l, mid, ls);
    build(mid + 1, r, rs);
    pushup(rt, l, r);
}
inline void update(int X, int C, int l, int r, int rt)
{
    if (l == r)
    {
        tr[rt].ans1 = 0;
        tr[rt].ans2 = 0;
        tr[rt].pre1 = 0;
        tr[rt].pre2 = 0;
        tr[rt].pre_1 = 0;
        tr[rt].suf1 = 0;
        tr[rt].suf2 = 0;
        tr[rt].suf_1 = 0;
        if (C != 1)
        {
            tr[rt].pre1 = tr[rt].suf1 = 1;
        }
        if (C != 2)
        {
            tr[rt].pre2 = tr[rt].suf2 = 1;
            if (C == 1)
                tr[rt].pre_1 = tr[rt].suf_1 = 1;
        }
        return;
    }
    int mid = (l + r) / 2;
    if (X <= mid)
        update(X, C, l, mid, ls);
    else
        update(X, C, mid + 1, r, rs);
    pushup(rt, l, r);
}
signed main()
{

    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> q;
    for (int i = 1; i <= n; i++)
        cin >> a[i];
    build(1, n, 1);
    while (q--)
    {
        int x, c;
        cin >> x >> c;
        update(x, c, 1, n, 1);
        cout << n * (n - 1) / 2 - tr[1].ans1 - tr[1].ans2 << "\n";
    }
}

```
