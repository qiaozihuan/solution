将线段按左端点升序排序。令 $f(c,j)$ 表示选择的线段中右端点最大的线段颜色为 $c$，对应的最大右端点为 $j$ 的方案数。

现在加入一条线段 $(l,r,c)$，考虑 $f(d,j)$ 如何转移：

+ 不选这条线段：直接继承，$f(d,j) \to f'(d,j)$。
+ 选：

  1. $j < l$：无交，颜色无限制，$f(d,j) \to f'(c,r)$。
  2. $l \le j \le r$：有交，要求 $d=c$，$f(c,j) \to f'(c,r)$。
  3. $j > r$：有交，要求 $d=c$，$f(c,j) \to f'(c,j)$。

特别地，也可以只选 $(l,r,c)$。

观察到每个状态转移到的状态要么是自己要么是 $(c,r)$。于是：

$$
\forall j, f'(c,j) \gets 2f(c,j)
$$

$$
f'(c,r) \gets f(c,r) + 1 + \sum_{j < l} \left(f(0,j)+f(1,j)\right) + \sum_{j \ge l \wedge j \le r} f(c,j)
$$

其余状态直接继承。

线段树维护区间乘、单点加、区间求和。时间复杂度 $O(n \log n)$。

::::success[]
```cpp
#include <iostream>
#include <cstring>
#include <cmath>
#include <queue>
#include <vector>
#include <set>
#include <algorithm>
#include <random>
#include <map>
#include <ctime>
#include <iomanip>
#include <cassert>
// #define int long long
#define lson (id << 1)
#define rson (id << 1 | 1)
#define endl '\n'

using namespace std;
typedef long long ll;
typedef unsigned long long ull;

const int N = 1e5 + 5, Mod = 998244353;

struct Segment {
    int l, r, c;
    bool operator<(const Segment& other) const {
        return l < other.l;
    }
} s[N];

ll T[2][N << 3], lzadd[2][N << 3], lzmul[2][N << 3];
int t[N << 1], tot;

void pushup(int p, int id) {
    T[p][id] = T[p][lson] + T[p][rson];
    if (T[p][id] >= Mod) T[p][id] -= Mod;
}

void build(int id, int l, int r) {
    for (int i = 0; i < 2; i ++) T[i][id] = lzadd[i][id] = 0, lzmul[i][id] = 1;
    if (l == r) return;
    int mid = (l + r) >> 1;
    build(lson, l, mid), build(rson, mid + 1, r);
    pushup(0, id), pushup(1, id);
}

void upd(int p, int id, int l, int r, int add, int mul) {
    if (mul != 1) {
        (T[p][id] *= mul) %= Mod;
        (lzadd[p][id] *= mul) %= Mod;
        (lzmul[p][id] *= mul) %= Mod;
    }
    if (add) {
        (T[p][id] += add) %= Mod;
        (lzadd[p][id] += add) %= Mod;
    }
}

void pushdown(int p, int id, int l, int r, int mid) {
    if (lzadd[p][id] || lzmul[p][id] != 1) {
        upd(p, lson, l, mid, lzadd[p][id], lzmul[p][id]), upd(p, rson, mid + 1, r, lzadd[p][id], lzmul[p][id]);
        lzadd[p][id] = 0, lzmul[p][id] = 1;
    }
}

void update(bool p, int id, int l, int r, int x, int y, int op, int v) {
    if (x > y || y < l || x > r) return;
    if (x <= l && r <= y) {
        upd(p, id, l, r, op == 1 ? v : 0, op == 2 ? v : 1);
        return;
    }
    int mid = (l + r) >> 1;
    pushdown(p, id, l, r, mid);
    update(p, lson, l, mid, x, y, op, v), update(p, rson, mid + 1, r, x, y, op, v);
    pushup(p, id);
}

ll query(pair<bool, bool> p, int id, int l, int r, int x, int y) {
    if (x > y || y < l || x > r) return 0;
    if (x <= l && r <= y) {
        ll res = p.first * T[0][id] + p.second * T[1][id];
        if (res >= Mod) res -= Mod;
        return res;
    }
    int mid = (l + r) >> 1;
    if (p.first) pushdown(0, id, l, r, mid);
    if (p.second) pushdown(1, id, l, r, mid);
    ll res = query(p, lson, l, mid, x, y) + query(p, rson, mid + 1, r, x, y);
    if (res >= Mod) res -= Mod;
    return res;
}

void solve() {
    int n; cin >> n;
    for (int i = 1; i <= n; i ++) {
        cin >> s[i].l >> s[i].r >> s[i].c;
        t[ ++ tot] = s[i].l, t[ ++ tot] = s[i].r;
    }
    sort(s + 1, s + n + 1);
    sort(t + 1, t + tot + 1);
    int m = unique(t + 1, t + tot + 1) - t - 1;
    for (int i = 1; i <= n; i ++) {
        s[i].l = lower_bound(t + 1, t + m + 1, s[i].l) - t;
        s[i].r = lower_bound(t + 1, t + m + 1, s[i].r) - t;
    }
    build(1, 1, m);
    for (int i = 1; i <= n; i ++) {
        update(s[i].c, 1, 1, m, s[i].r, m, 2, 2);
        ll sum = 1;
        sum += query({!s[i].c, s[i].c}, 1, 1, m, s[i].l, s[i].r - 1);
        sum += query({1, 1}, 1, 1, m, 1, s[i].l - 1);
        if (sum >= Mod) sum -= Mod;
        update(s[i].c, 1, 1, m, s[i].r, s[i].r, 1, sum);
    }
    cout << (T[0][1] + T[1][1] + 1) % Mod << endl;
    tot = 0;
}

const bool TEST = false;

signed main() {
    clock_t start = clock();
    // freopen("data.txt", "r", stdin);
    // freopen("", "w", stdout);
    ios::sync_with_stdio(0), cin.tie(0);
    int T; cin >> T;
    while (T --) solve();
    if (TEST) cerr << "time used: " << (double)(clock() - start) / 1000 << "ms\n";
    return 0;
}
```
::::
