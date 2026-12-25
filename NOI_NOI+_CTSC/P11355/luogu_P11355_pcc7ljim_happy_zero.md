一次操作相当于 $(x,y)\to (2c_i-x,2c_j-y)$，令 $d=x-y$，则将 $d\leftarrow 2(c_i-c_j)-d$，那么根据裴蜀定理，$d$ 能变为 $0$ 的充要条件是 $2\gcd(c_i,c_j)\mid d$（正负号不用管因为相反一下就行了）。

考虑每次操作一定是操作 $f$ 相邻的，否则一定可以拆成若干个相邻的，限制和 $\gcd$ 不变但答案更优。

于是按 $f$ 从小到大排序，对于每一次二分答案 $x$，计算所有 $\le x$ 的 $|f_i-f_{i+1}|$ 是否符合条件。

注意到多组询问+二分，所以整体二分+线段树即可，总复杂度 $O(n\log^2n+q\log n)$。

```cpp
#include <bits/stdc++.h>
#define ls(k) (k << 1)
#define rs(k) (k << 1 | 1)
typedef long long ll;
using namespace std;
const int N = 5e4 + 5;
struct node { 
    int c, f, id; 
    bool operator<(node x) const { return f < x.f; }
    bool operator==(node x) const { return f == x.f; }
    bool operator<=(node x) const { return f <= x.f; }
} a[N], b[N];
struct qry { int l, r, x, y, id; };
int n, c[N], f[N], t[N << 2], lazy[N], ans[N];
bool cmp(node x, node y) {
    return x.f < y.f;
}
inline void pushup(int k) {
    t[k] = __gcd(t[ls(k)], t[rs(k)]);
}
void updata(int k, int l, int r, int x, int v) {
    if (l == r) return t[k] = v, void();
    int m = l + r >> 1;
    if (x <= m) updata(ls(k), l, m, x, v);
    else updata(rs(k), m + 1, r, x, v);
    pushup(k);
}
int query(int k, int l, int r, int L, int R) {
    if (L <= l && r <= R) return t[k];
    int m = l + r >> 1, res = 0;
    if (L <= m) res = query(ls(k), l, m, L, R);
    if (R > m) res = __gcd(res, query(rs(k), m + 1, r, L, R));
    return res;
}
void solve(int l, int r, vector <qry> p) {
    if (l == r) {
        updata(1, 1, n, b[l].id, b[l].c);
        for (auto i : p) {
            ll w = 2 * query(1, 1, n, i.l, i.r);
            ans[i.id] = (!w || (i.y - i.x) % w ? -1 : b[l].f);
        }
        updata(1, 1, n, b[l].id, 0);
        return;
    } 
    vector <qry> p1, p2; int m = l + r >> 1;
    for (int i = l; i <= m; i++) 
        updata(1, 1, n, b[i].id, b[i].c);
    for (auto i : p) {
        ll t = 2 * query(1, 1, n, i.l, i.r);
        if (!t || (i.y - i.x) % t) p2.push_back(i);
        else p1.push_back(i);
    }
    solve(m + 1, r, p2);
    for (int i = l; i <= m; i++) 
        updata(1, 1, n, b[i].id, 0);
    solve(l, m, p1);
}
int main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int q; cin >> n >> q;
	for (int i = 1; i <= n; i++) cin >> a[i].c;
	for (int i = 1; i <= n; i++) cin >> a[i].f;
	sort(a + 1, a + 1 + n, cmp); vector <qry> p; 
    for (int i = 2; i <= n; i++) {
        node t; t.c = a[i].c - a[i - 1].c;
        t.f = a[i].f - a[i - 1].f, t.id = i; b[i - 1] = t;
    }
    sort(b + 1, b + n);
	for (int i = 1; i <= q; i++) {
        qry t; cin >> t.x >> t.y >> t.l >> t.r; t.id = i;
        t.l = lower_bound(a + 1, a + 1 + n, (node){0, t.l, 0}) - a;
        t.r = upper_bound(a + 1, a + 1 + n, (node){0, t.r, 0}) - a - 1;
        if (t.l >= t.r) ans[i] = t.x == t.y ? 0 : -1;
        else t.l++, p.push_back(t);
    }
    solve(1, n - 1, p);
    for (int i = 1; i <= q; i++)
        cout << ans[i] << ' ';
	return 0;
}
```
