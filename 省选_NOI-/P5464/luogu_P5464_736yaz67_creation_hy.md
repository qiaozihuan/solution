显然题意等价于选出的区间连通且任意三个区间都没有交集，于是可以将区间按左端点排序，那么只需要考虑右端点即可。

容易写出 dp $f_{i,j}$ 表示当前已选区间最大右端点为 $j$，次大右端点为 $i$ 时的方案数，假设新区间为 $[l,r]$，那么仅当 $i<l$ 且 $l\le j$ 时这个区间可以选（相当于钦定右端点最大的区间和该区间有交，次大区间无交）。

然后可以发现当前区间和最大区间右端点都比次大要大，于是可以写出转移：

$f_{\min(r,j),\max(r,j)}=\displaystyle\sum_{i<l,l\le j} f_{i,j}$

发现枚举 $j$ 后 $i$ 条件单调，树状数组维护即可。~~好像都不用树状数组~~

时间复杂度 $O(n^2\log n)$

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 4005;
const int mod = 1e9 + 7;
int n;
ll ans;
struct node
{
    int l, r;
    inline bool operator<(const node &t) const
    {
        return l == t.l ? r < t.r : l < t.l;
    }
} a[N];
struct BIT
{
    ll sum[N];
    inline int lowbit(int x) { return x & -x; }
    inline void add(int x, int k)
    {
        for (; x < N; x += lowbit(x))
            (sum[x] += k) %= mod;
    }
    inline ll query(int x)
    {
        ll res = 0;
        for (; x; x -= lowbit(x))
            (res += sum[x]) %= mod;
        return res;
    }
} tr[N];
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n;
    for (int i = 1; i <= n; i++)
        cin >> a[i].l >> a[i].r, a[i].l++, a[i].r++;
    sort(a + 1, a + 1 + n);
    for (int i = 1; i <= n; i++)
    {
        for (int j = a[i].l; j < N; j++)
        {
            int k1 = min(a[i].r, j), k2 = max(a[i].r, j), w = tr[j].query(a[i].l - 1);
            (ans += w) %= mod, tr[k2].add(k1, w);
        }
        (ans += 1) %= mod, tr[a[i].r].add(1, 1);
    }
    cout << ans << '\n';
    return 0;
}
```
