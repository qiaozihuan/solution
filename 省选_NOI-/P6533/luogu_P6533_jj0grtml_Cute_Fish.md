建议降绿。

修改，询问不难想到线段树维护，于是考虑记录 $f_i$ 表示选 $i$ 张彩色画的选法，合并左右子树，考虑枚举各取多少个，方案数相乘，很显然是对的。时间复杂度 $O(nc^2+q\log n c^2)$。特别要注意空间别爆炸了。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
// #define int ll
#define ls rt << 1
#define rs rt << 1 | 1
const int N = 1e5 + 7;
const int mod = 10007;
int n, m, c, a[N], b[N];
struct node
{
    int f[21];
} tr[N << 2];
inline void pushup(int rt)
{
    for (int i = 0; i <= c; i++)
        tr[rt].f[i] = 0;
    for (int i = 0; i <= c; i++)
        for (int j = 0; j <= c; j++)
            (tr[rt].f[min(i + j, c)] += tr[ls].f[i] * tr[rs].f[j] % mod) %= mod;
    return;
}
inline void build(int l, int r, int rt)
{
    if (l == r)
    {
        tr[rt].f[0] = b[l];
        tr[rt].f[1] = a[r];
        return;
    }
    int mid = (l + r) / 2;
    build(l, mid, ls);
    build(mid + 1, r, rs);
    pushup(rt);
    return;
}
inline void update(int X, int l, int r, int rt)
{
    if (l == r)
    {
        tr[rt].f[0] = b[l];
        tr[rt].f[1] = a[r];
        return;
    }
    int mid = (l + r) / 2;
    if (X <= mid)
        update(X, l, mid, ls);
    else
        update(X, mid + 1, r, rs);
    pushup(rt);
    return;
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> c;
    for (int i = 1; i <= n; i++)
        cin >> a[i], a[i] %= mod;
    for (int i = 1; i <= n; i++)
        cin >> b[i], b[i] %= mod;
    build(1, n, 1);
    cin >> m;
    while (m--)
    {
        int x, A, B;
        cin >> x >> A >> B;
        A %= mod;
        B %= mod;
        a[x] = A;
        b[x] = B;
        update(x, 1, n, 1);
        cout << tr[1].f[c] << "\n";
    }
}
```
:::
