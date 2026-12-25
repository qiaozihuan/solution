对于这种题目，经典的想法是先想想如何判断一个最终状态是否合法。

不难发现，对于 $\forall i,j $，若有 $a_i + a_j \gt k$，则这两个数在最终序列中的相对顺序不会发生改变，而其它的可以随意交换位置。

所以我们考虑一种将数插入数列的顺序，使得这些限制逐渐减弱或加强，从而可以被维护。

我们不妨从大到小依次加入。对于当前插入的值 $v$，我们记录一个 `vector<int> g`，存储它出现的下标。对于每个下标 $x$，我们找到左右两侧第一个无法交换的位置 $l$ 和 $r$。随着 $v$ 的下降，这些位置显然可以简单的使用双指针和 set 完成。

同时，我们与上一个 $l$ 和 $r$ 进行比较。不难发现，这两段区间要么相离，要么相等。若相等则合并后 `++ cnt`，否则计算当前段贡献。设当前区间 $l + 1 \sim r - 1$ 中有 $m$ 个大于等于 $v$ 的数，则对答案的贡献为 $C_m^{cnt}$，因为大于等于 $v$ 的数无论如何交换，它们一定会留在区间 $l + 1 \sim r - 1$ 中。而组合数部分使用插板法即可得到。

维护可以用 BIT 或者线段树，并且预处理组合数。时间复杂度 $O(n \log n)$，空间复杂度 $O(n)$。

::::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN = 3e5 + 10, mod = 1e9 + 7;
int n, k, a[MAXN], m, val[MAXN];
int t[MAXN << 2], fac[MAXN], inv[MAXN];
pair<int, int> b[MAXN];
vector<int>p[MAXN];
set<int>s;
int qkp(int x, int y) {
    int res = 1;
    while(y) {
        if(y & 1) res = 1ll * res * x % mod;
        x = 1ll * x * x % mod;
        y >>= 1;
    }
    return res;
}
int C(int x, int y) {
    if(y <= 0 || x <= 0 || x >= y) return 1;
    return 1ll * fac[y] * inv[x] % mod * inv[y - x] % mod;
}
void update(int l, int r, int p, int rt) {
    ++ t[rt];
    if(l == r) return;
    int m = l + r >> 1;
    if(p <= m) update(l, m, p, rt << 1);
    else update(m + 1, r, p, rt << 1 | 1);
}
int query(int l, int r, int L, int R, int rt) {
    if(L > R) return 0;
    if(L <= l && r <= R) return t[rt];
    int m = l + r >> 1, res = 0;
    if(L <= m) res = query(l, m, L, R, rt << 1);
    if(m < R) res += query(m + 1, r, L, R, rt << 1 | 1);
    return res;
}
signed main() {
    ios::sync_with_stdio(false); cin.tie(0);
    cin >> n >> k;
    fac[0] = inv[0] = 1;
    for(int i = 1; i <= n; i ++) fac[i] = 1ll * i * fac[i - 1] % mod;
    inv[n] = qkp(fac[n], mod - 2);
    for(int i = n - 1; i; i --) inv[i] = 1ll * (i + 1) * inv[i + 1] % mod;
    for(int i = 1; i <= n; i ++) {
        cin >> a[i];
        b[i] = {a[i], i};
    }
    sort(b + 1, b + n + 1);
    for(int i = 1; i <= n; i ++) {
        if(b[i].first != b[i - 1].first) {
            p[++ m].push_back(b[i].second);
            val[m] = b[i].first;
        }
        else p[m].push_back(b[i].second);
    }
    int pos = 1, ans = 1;
    for(int i = 0; i <= n + 1; i ++) s.insert(i);
    for(int i = m; i; i --) {
        while(pos <= m && val[pos] + val[i] <= k) {
            for(int x : p[pos]) s.erase(x);
            ++ pos;
        }
        int ll = 0, rr = 0, cnt = 0;
        for(int x : p[i]) {
            update(1, n, x, 1);
            int l = *prev(s.lower_bound(x));
            int r = *s.lower_bound(x);
            if(rr <= l) {
                ans = 1ll * ans * C(cnt, query(1, n, ll + 1, rr - 1, 1)) % mod;
                ll = l, rr = r, cnt = 1;
            }
            else ++ cnt;
        }
        ans = 1ll * ans * C(cnt, query(1, n, ll + 1, rr - 1, 1)) % mod;
    }
    cout << ans;
}
```

::::
