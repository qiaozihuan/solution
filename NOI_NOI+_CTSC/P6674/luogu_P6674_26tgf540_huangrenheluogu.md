$dp_i$ 表示前 $i$ 位的答案。对于 $i$，如果从 $dp_j$ 转移，应当满足 $a_{j+1}=a_i$。于是可以记录每个点在当前颜色的标号。

现在考虑贡献函数，发现是 $(x-a)^{\frac k2}+b$ 类似的函数。因为 $a$ 是不同的整数，因此最多只会有一个交点。证明考虑在 $a,b$ 小的点超过 $a,b$ 大的点之后，前者 $x$ 变化 $1$ 的变化量是更大的。用李超树维护即可。

感觉可以用单调队列之类的东西维护，没有写，不知道对不对。

```cpp
#include <bits/stdc++.h>
#define mid (l + r >> 1)
#define ls tr[p].lc
#define rs tr[p].rc
using namespace std;
const int N = 1e6 + 5;
int k, n, a[N], buc[N], id[N], mx, rt[N];
double val[N], dp[N];
struct node {
    int lc, rc, tag;
}tr[N];
struct ds {
    double b;
    int st;
    inline double calc(int ed) {
        if(ed < st) return b;
        return val[ed - st] + b;
    }
}L[N];
inline void read(int &x) {
    x = 0;
    char c = getchar();
    while('0' > c || c > '9') c = getchar();
    while('0' <= c && c <= '9') {
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
}
inline bool cmp(int u, int v, int X) {
    if(!u || !v) return u > v;
    return L[u].calc(X) > L[v].calc(X);
}
int idx;
inline void ins(int &p, int l, int r, int u) {
    if(!p) p = ++idx;
    int &v = tr[p].tag;
    if(cmp(u, v, mid)) swap(u, v);
    if(cmp(u, v, l)) ins(ls, l, mid, u);
    if(cmp(u, v, r)) ins(rs, mid + 1, r, u);
}
inline double query(int p, int l, int r, int x) {
    if(!p) return 0.0;
    double res = L[tr[p].tag].calc(x);
    if(mid >= x) res = max(res, query(ls, l, mid, x));
    else res = max(res, query(rs, mid + 1, r, x));
    return res;
}
int main() {
    // freopen("choice.in", "r", stdin);
    // freopen("choice.out", "w", stdout);
    read(k), read(n);
    for(int i = 1; i <= n; i++) read(a[i]);
    if(k == 2) {
        printf("%d\n", n);return 0;
    }
    for(int i = 1; i <= n; i++) {
        id[i] = ++buc[a[i]];
    }
    mx = *max_element(id + 1, id + n + 1);
    for(int i = 1; i <= mx; i++) {
        val[i] = pow(i, k * 0.5);
    }
    for(int i = 1; i <= n; i++) {
        dp[i] = max(dp[i - 1] + 1, query(rt[a[i]], 1, buc[a[i]], id[i]));
        // cerr << i << ' ' << dp[i] << endl;
        L[i].b = dp[i - 1], L[i].st = id[i] - 1;
        ins(rt[a[i]], 1, buc[a[i]], i);
    }
    printf("%.10lf\n", dp[n]);
    return 0;
}
```
