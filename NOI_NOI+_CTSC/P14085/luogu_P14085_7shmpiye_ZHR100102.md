考虑冒泡排序对应序列上区间的一个常用结论：序列 $A$ 冒泡排序 $C$ 轮后，前缀 $[1, i]$ 中元素构成的可重集由前缀 $[1, \min\{|A|, i+C\}]$ 中最小的 $i$ 个数构成。

证明可以考虑 $01$ 转化，将 $a_i$ 变成 $[a_i \ge T]$。每一轮冒泡排序后序列中的 $0$ 都会向前移动一格，直到无法移动。因此前缀 $[1, i]$ 在 $C$ 轮后 $0$ 的个数即为 $[1, \min\{|A|,i+C\}]$ 中 $0$ 的个数，因此当 $T$ 取 $[1, \min\{|A|, i+C\}]$ 中第 $i$ 小加 $1$ 的时候区间被 $0$ 填满，也就是 $[1, i]$ 的可重集。

因此使用可持久化线段树维护区间可重集，并支持查询前 $k$ 小和的操作即可。

时间复杂度 $O(n\log n)$。注意可持久化线段树的空间问题，如果数组开太大赛场上会直接 MLE，然后和我一样光荣地爆零。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define ls(x) (tr[x].ls)
#define rs(x) (tr[x].rs)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int N = 1e6 + 10, MXV = 1e9;
ll n, q, a[N];

struct Node {
    int ls, rs;
    ll occ, sum;
};

struct Persegtree {
    Node tr[35 * N];
    int idx = 0, root[N];
    void update(int xp, int &p, int l, int r, int val) {
        p = ++idx;
        tr[p] = tr[xp];
        tr[p].occ++; tr[p].sum += val;
        if(l == r) return;
        int mid = (l + r) >> 1;
        if(val <= mid) update(ls(xp), ls(p), l, mid, val);
        else update(rs(xp), rs(p), mid + 1, r, val);
    }
    ll query(int xp, int p, int l, int r, ll k) {
        if(!p) return 0;
        if(l == r) return 1ll * min(k, tr[p].occ - tr[xp].occ) * l;
        int mid = (l + r) >> 1;
        int locc = tr[ls(p)].occ - tr[ls(xp)].occ;
        if(locc >= k) return query(ls(xp), ls(p), l, mid, k);
        else return query(rs(xp), rs(p), mid + 1, r, k - locc) + tr[ls(p)].sum - tr[ls(xp)].sum;
    }
} tr1;

int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> q;
    for(int i = 1; i <= n; i++) {
        cin >> a[i];
        tr1.update(tr1.root[i - 1], tr1.root[i], 0, MXV, a[i]);
    }
    while(q--) {
        int l, r, k, x, y;
        cin >> l >> r >> k >> x >> y;
        int X = x + l - 1;
        int Y = y + l - 1;
        ll res = 0;
        res += tr1.query(tr1.root[l - 1], tr1.root[min(r, Y + k)], 0, MXV, y);
        if(X > l) res -= tr1.query(tr1.root[l - 1], tr1.root[min(r, X - 1 + k)], 0, MXV, x - 1);
        cout << res << "\n";
    }
    return 0;
}
```
