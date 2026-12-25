注意到字符集未知且操作 $1$ 只给出相等约束，因此两个子串一定不相等当且仅当长度不同，即 $b - a \neq y - x$。

长度相同时，两个子串一定相等当且仅当对应位置均在同一等价类中，否则为 `Unknown`。

考虑用颜色 $c_i$ 表示位置 $i$ 所在的等价类，初始时 $c_i = i$，并用树状数组维护 $c$ 序列的正反双哈希。

进一步注意到，等价类的有效合并至多发生 $n - 1$ 次。

因此对于操作 $1$，每次在当前区间 $[l, r]$ 内二分最长的对称匹配长度 $k$，定位到第一对颜色不同的位置 $(l + k, r - k)$ 并启发式合并，再令 $l \leftarrow l + k + 1, r \leftarrow r - k - 1$ 重复该过程，直至剩余区间回文即可。

对于操作 $2$，长度相同时直接比较两段区间的正向哈希值即可。

启发式合并共产生 $O(n \log n)$ 次单点修改，二分定位至多执行 $n - 1$ 次，时间复杂度 $O(n \log^2 n + q \log n)$，空间复杂度 $O(n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

const int N = 100005;

struct hsh {
    int n, mod, bs;
    int t1[N], t2[N], pw[N];

    void init(int len, int m, int b) {
        n = len;
        mod = m;
        bs = b;
        pw[0] = 1;
        for (int i = 1; i <= n; i++) {
            t1[i] = 0;
            t2[i] = 0;
            pw[i] = pw[i - 1] * bs % mod;
        }
    }

    void add(int t[], int x, int v) {
        for (int i = x; i <= n; i += i & -i) {
            t[i] += v;
            if (t[i] >= mod) {
                t[i] -= mod;
            }
        }
    }

    int qry(int t[], int x) {
        int res = 0;
        for (int i = x; i > 0; i -= i & -i) {
            res += t[i];
            if (res >= mod) {
                res -= mod;
            }
        }
        return res;
    }

    void upd(int p, int d) {
        int v = (d % mod + mod) % mod;
        add(t1, p, v * pw[p] % mod);
        add(t2, p, v * pw[n - p + 1] % mod);
    }

    int g1(int l, int r) {
        int res = qry(t1, r) - qry(t1, l - 1);
        if (res < 0) {
            res += mod;
        }
        return res;
    }

    int g2(int l, int r) {
        int res = qry(t2, r) - qry(t2, l - 1);
        if (res < 0) {
            res += mod;
        }
        return res;
    }

    bool eq(int a, int b, int x, int y) {
        int v1 = g1(a, b);
        int v2 = g1(x, y);
        if (a <= x) {
            v1 = v1 * pw[x - a] % mod;
        } else {
            v2 = v2 * pw[a - x] % mod;
        }
        return v1 == v2;
    }

    bool pal(int l, int r, int len) {
        int v1 = g1(l, l + len - 1);
        int v2 = g2(r - len + 1, r);
        int p1 = l;
        int p2 = n - r + 1;
        if (p1 <= p2) {
            v1 = v1 * pw[p2 - p1] % mod;
        } else {
            v2 = v2 * pw[p1 - p2] % mod;
        }
        return v1 == v2;
    }
};

hsh h1, h2;
int c[N];
vector<int> g[N];

bool eq(int a, int b, int x, int y) {
    return h1.eq(a, b, x, y) && h2.eq(a, b, x, y);
}

bool pal(int l, int r, int len) {
    return h1.pal(l, r, len) && h2.pal(l, r, len);
}

void mrg(int x, int y) {
    int u = c[x];
    int v = c[y];
    if (u == v) {
        return;
    }
    if (g[u].size() > g[v].size()) {
        swap(u, v);
    }
    for (int p : g[u]) {
        h1.upd(p, v - c[p]);
        h2.upd(p, v - c[p]);
        c[p] = v;
        g[v].push_back(p);
    }
    g[u].clear();
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);

    int n, q;
    cin >> n >> q;

    mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());
    int b1 = rnd() % 500000 + 200000;
    int b2 = rnd() % 500000 + 200000;
    h1.init(n, 1000000007, b1);
    h2.init(n, 1000000009, b2);

    for (int i = 1; i <= n; i++) {
        c[i] = i;
        g[i].push_back(i);
        h1.upd(i, i);
        h2.upd(i, i);
    }

    while (q--) {
        int op;
        cin >> op;
        if (op == 1) {
            int l, r;
            cin >> l >> r;
            while (l < r) {
                int len = (r - l + 1) / 2;
                if (pal(l, r, len)) {
                    break;
                }
                int lo = 0;
                int hi = len - 1;
                int ok = 0;
                while (lo <= hi) {
                    int mid = (lo + hi) / 2;
                    if (mid == 0 || pal(l, r, mid)) {
                        ok = mid;
                        lo = mid + 1;
                    } else {
                        hi = mid - 1;
                    }
                }
                mrg(l + ok, r - ok);
                l += ok + 1;
                r -= ok + 1;
            }
        } else {
            int a, b, x, y;
            cin >> a >> b >> x >> y;
            if (b - a != y - x) {
                cout << "Not equal\n";
            } else if (eq(a, b, x, y)) {
                cout << "Equal\n";
            } else {
                cout << "Unknown\n";
            }
        }
    }

    return 0;
}

```
