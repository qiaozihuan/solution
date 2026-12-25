感觉顶多蓝。

先将 $S$ 拷贝一份接在后面，定义操作序列为 $a$。对于一对 $(A, B)$，设起点分别为 $i, j$，那么 $\operatorname{hamming}([i, i + k - 1]) - \operatorname{hamming}([j, j + k - 1]) \ge 0$。令 $d = (j - i) \bmod n$，则 $\operatorname{hamming}([i, i + k - 1]) - \operatorname{hamming}([i + d, i + d + k - 1]) \ge 0$，注意到两段区间的交集为 $[i + d, i + k - 1]$，这一部分抵消掉后条件变为 $\operatorname{hamming}([i, i + d - 1]) - \operatorname{hamming}([i + k, i + k + d - 1]) \ge 0$。

令 $f_d(i) = \operatorname{hamming}([i, i + d - 1])$，那么题目就等价于要求 $\forall 0 \le k < n, f_d(i) \ge f_d(i + k)$。这意味着对于一个 $d$，满足条件的对数就是所有 $f_d(i)$ 里最大值的个数。这个东西用线段树是容易维护的。对于每次修改，我们求出所有包含 $a_i$ 下标的位置 $[a_i - d + 1, a_i]$，直接区间加法就行。但是有些对会算重，所以用我们每次用 KMP 算法求出 $s$ 的最小循环节 $p$，将答案除以 $(\frac{n}{p})^2$ 即可。

直接在线做的话时间复杂度是 $O(n^2\log n)$，但是空间复杂度是 $O(n^2)$ 的，无法通过。于是离线处理，这样就不用开 $n - 1$ 颗线段树了。空间复杂度 $O(n)$。

```cpp
/*
 * author: LostKeyToReach
 * created time: 2026-04-05 12:17:06
 */
#include <bits/stdc++.h>
#define int long long
#define id(l, r) ((l + r) | ((l) != (r)))
#define ls id(l, mid)
#define rs id(mid + 1, r)
#define vi std::vector<int>
#define eb emplace_back
using ll = long long;
using pii = std::pair<int, int>;
#define all(x) (x).begin(),(x).end()
#define sz(x) ((int)(x).size())
#define chkmax(x, y) x = std::max(x, y)
#define chkmin(x, y) x = std::min(x, y)
int fio = (std::cin.tie(0)->sync_with_stdio(0), 0);
constexpr int N = 2e3 + 5;
int n, a[N], s[N], nxt[N], d[N], ans[N];
struct Node {
    int mx, cnt, tag;
}; 
struct Segtree {
    int n;
    std::vector<Node> c; 
    Segtree(int n = 1) : n(n), c(n * 2 + 2) {}
    void build(int x, int l, int r) {
        c[x].cnt = r - l + 1;
        c[x].mx = c[x].tag = 0;
        if (l == r) return ;
        int mid = (l + r) >> 1;
        build(ls, l, mid), build(rs, mid + 1, r);
    }
    void apply(int x, int v) {
        c[x].mx += v, c[x].tag += v;
    }
    void pushdown(int x, int l, int r) {
        int mid = (l + r) >> 1;
        apply(ls, c[x].tag), apply(rs, c[x].tag);
        c[x].tag = 0;
    }
    void pushup(int x, int l, int r) {
        int mid = (l + r) >> 1;
        c[x].mx = std::max(c[ls].mx, c[rs].mx);
        c[x].cnt = 0;
        if (c[x].mx == c[ls].mx) c[x].cnt += c[ls].cnt;
        if (c[x].mx == c[rs].mx) c[x].cnt += c[rs].cnt;
    }
    void modify(int x, int l, int r, int ql, int qr, int v) {
        if (ql > r || qr < l) return ;
        if (ql <= l && r <= qr) return apply(x, v);
        int mid = (l + r) >> 1;
        pushdown(x, l, r);
        modify(ls, l, mid, ql, qr, v);
        modify(rs, mid + 1, r, ql, qr, v);
        pushup(x, l, r);
    }
    void add(int l, int r, int v) {
        modify(1, 1, n, std::max(1ll, l), r, v);
        if (l < 1) modify(1, 1, n, l + n, n, v);
    }
} sgt;
int32_t main() {
    int t; std::cin >> t;
    while (t--) {
        std::cin >> n, sgt = Segtree(n);
        for (int i = 1; i <= n; ++i)
            std::cin >> a[i], s[i] = 0;
        for (int i = 1; i <= n; ++i)
            s[a[i]] ^= 1, d[i] = (s[a[i]] ? 1 : -1), ans[i] = n; // d = 0 的答案
        for (int i = 1; i < n; ++i) {
            sgt.build(1, 1, n);
            for (int j = 1; j <= n; ++j) {
                sgt.add(a[j] - i + 1, a[j], d[j]);
                ans[j] += sgt.c[1].cnt;
            }
        }
        for (int i = 1; i <= n; ++i) s[i] = 0;
        for (int i = 1; i <= n; ++i) {
            s[a[i]] ^= 1;
            for (int j = 2; j <= n; ++j) {
                int k = nxt[j - 1];
                while (k > 0 && s[j] != s[k + 1]) k = nxt[k];
                if (s[j] == s[k + 1]) ++k;
                nxt[j] = k;
            }
            int len = n % (n - nxt[n]) ? n : n - nxt[n];
            std::cout << ans[i] / ((n / len) * (n / len)) << " \n"[i == n];
        }   
    }
}
```
