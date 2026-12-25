毛毛虫做法。

首先给每个点换点权，设点 $i$ 新点权为 $b_i$，则若 $a_i<a_{i-1}$，我们将 $b_i$ 设为最小的正整数 $c$ 使得 $a_i\times 2^c\geq a_{i-1}$，否则，我们将 $b_i$ 设为最大的负整数 $c$ 使得 $a_{i-1} \times 2^{-c}\leq a_i$。

然后我们可以写出一个暴力，记 $s$ 表示当前前面的数操作了几次，那么回答询问时可以从 $l+1$ 到 $r$ 扫一遍，对于每个 $i\in [1+1,r]$ 将 $s$ 加上 $b_i$ 后对 $0$ 取较大值，并将答案累加 $s$ 即可。时间复杂度 $O(nq)$。

发现这个东西长得很像最大子段和，先可以转化为对于每个点为右端点找到一个左端点使得 $\sum b_i$ 最大。

考虑优化。离线询问，对左端点从大到小扫描线，记 $f_i$ 表示扫到当前左端点时 $i$ 的操作次数，不难发现每次加入左端点（设加入左端点为 $l$）时只会对 $f$ 中满足 $\sum_{i=l}^p b_p>0$ 的 $p$ 有贡献，考虑到被贡献的 $p$ 是一段以 $l+1$ 为左端点的区间，可以简单二分求出右端点。

右端点的求法：对 $b$ 做前缀和，设前缀和数组为 $s$。则约束转化为 $s_p>s_{l-1}$。二分右端点，`check` 相当于一个对 $s$ 的 rmq，可以 ST 表处理。

求出被贡献的区间后，我们可以用线段树维护 $f$。注意到这里被贡献的区间进行的修改本质上是将最后选择的区间的左端点变为 $i$，可以打懒标记做掉。

那么就做完了，时间复杂度 $O(n\log n)$，空间复杂度 $O(n\log n)$，若将 ST 表换为更优秀的 rmq 数据结构可以做到 $O(n)$ 的空间复杂度。

```cpp
#include <bits/stdc++.h>

using i64 = long long;
using u64 = unsigned long long;
using u32 = unsigned;
using i128 = __int128;
using u128 = unsigned __int128;

constexpr bool dbg = 0;

inline void File(std::string c) {
    std::string c1 = c + ".in", c2 = c + ".out";
    freopen(c1.c_str(), "r", stdin);
    freopen(c2.c_str(), "w", stdout);
}

namespace io {
    //
};
using io::rd;
using io::pt;
using io::ptstr;

using vi = std::vector<int> ;
using vI = std::vector<i64> ;
using str = std::string;
#define pub push_back
#define all(p) p.begin(), p.end()

#define int i64

constexpr int N = 2.5e5 + 5;

int n, q;
int ans[N];

std::vector<std::pair<int, int> > qy[N];

int f[N];
int sm[N];
int st[20][N];

inline int qmn(int l, int r) {
    int dd = std::__lg(r - l + 1);
    return std::min(st[dd][l], st[dd][r - (1 << dd) + 1]);
}

constexpr int inf = -1e18;

namespace sgt {
    int d[N << 2], b[N << 2];
    #define ls (p << 1)
    #define rs (p << 1 | 1)
    inline void psu(int p) {
        d[p] = d[ls] + d[rs];
    }
    inline void psd(int p, int l, int r) {
        if (b[p] > inf) {
            int mid = (l + r) >> 1;
            d[ls] = (mid - l + 1) * b[p], d[rs] = (r - mid) * b[p];
            b[ls] = b[p], b[rs] = b[p];
            b[p] = inf;
        }
    }
    inline void bd(int p, int l, int r) {
        b[p] = inf;
        if (l == r) {
            d[p] = f[l];
            return ;
        }
        int mid = (l + r) >> 1;
        bd(ls, l, mid), bd(rs, mid + 1, r);
        psu(p);
    }
    inline void upd(int p, int l, int r, int s, int t, int v) {
        if (l <= s && t <= r) {
            d[p] = (t - s + 1) * v, b[p] = v;
            return ;
        }
        psd(p, s, t);
        int mid = (s + t) >> 1;
        if (l <= mid) {
            upd(ls, l, r, s, mid, v);
        }
        if (mid < r) {
            upd(rs, l, r, mid + 1, t, v);
        }
        psu(p);
    }
    inline int qry(int p, int l, int r, int s, int t) {
        if (l <= s && t <= r) {
            return d[p];
        }
        psd(p, s, t);
        int mid = (s + t) >> 1, as = 0;
        if (l <= mid) {
            as += qry(ls, l, r, s, mid);
        }
        if (mid < r) {
            as += qry(rs, l, r, mid + 1, t);
        }
        return as;
    }
} 

int ss[N];

signed main() {
    
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr), std::cout.tie(nullptr);

    n = rd(), q = rd();
    vi a(n + 1), b(n + 1);
    for (int i = 1; i <= n; i++) {
        a[i] = rd();
    }
    b[1] = 0;
    for (int i = 2; i <= n; i++) {
        i64 t1 = a[i - 1], t2 = a[i];
        if (t1 > t2) {
            while (t2 < t1) {
                b[i]++;
                t2 *= 2;
            }
        } else if (t1 < t2) {
            while (t1 < t2) {
                b[i]--;
                t1 *= 2;
            }
            if (t1 > t2) {
                b[i]++;
            }
        }
    }
    for (int i = 1; i <= n; i++) {
        sm[i] = sm[i - 1] + b[i];
    }
    for (int i = 1; i <= n; i++) {
        ss[i] = ss[i - 1] + sm[i];
    }
    for (int i = 1, l, r; i <= q; i++) {
        l = rd(), r = rd();
        qy[l].emplace_back(r, i);
    }
    for (int i = 1; i <= n; i++) {
        f[i] = sm[i];
    }
    for (int i = 1; i <= n; i++) {
        st[0][i] = sm[i];
    }
    int up = std::__lg(n);
    for (int i = 1; i <= up; i++) {
        for (int j = 1; j + (1 << (i - 1)) <= n; j++) {
            st[i][j] = std::min(st[i - 1][j], st[i - 1][j + (1 << (i - 1))]);
        }
    }
    sgt::bd(1, 1, n);
    for (int i = n; i; i--) {
        int ll = i + 1, rr = i;
        int L = i + 1, R = n;
        while (L <= R) {
            int mid = (L + R) >> 1;
            if (qmn(i + 1, mid) >= sm[i]) {
                rr = mid;
                L = mid + 1;
            } else {
                R = mid - 1;
            }
        }
        if (ll <= rr) {
            sgt::upd(1, ll, rr, 1, n, sm[i]);
        }
        for (auto v : qy[i]) {
            ans[v.second] -= sgt::qry(1, i + 1, v.first, 1, n);
            ans[v.second] += ss[v.first] - ss[i];
        }
    }
    for (int i = 1; i <= q; i++) {
        pt(ans[i], '\n');
    }
    
    return (0 ^ 0);
}
```
