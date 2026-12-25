二合一，感觉也可以改成 C1 + C2。

## T=1

$s_{i,j}=0$ 的位显然不会有额外贡献，对于这些位正常线段树做即可。

在 $s_{i,j} = 1$ 的位上贪心地只考虑最高位，如果对应位 $a_{k,j} = 1$，异或后会损失这一位，故不异或；如果对应位 $a_{k,j} = 0$，不异或会损失这一位，故异或上 $s_i$。

我们给每个 $s_i$ 的最高位开一颗线段树，当前位为 $1$ 存原值，否则存取反后的值，查询先查原值的 and 和，然后再查新值的 and 和，前面只取 $s_{i,j} = 0$ 的位，后面只取 $s_{i,j} = 1$ 的位合起来即可，时间复杂度 $O(q (\log n + \log V))$。

然后空间炸了，注意到每个询问只用到两颗线段树，把 $s_i$ 最高位不同的询问离线下来分别处理，相同的塞到一起只开一颗线段树，空间即可做到线性。

## T=2

像 $T = 1$ 一样只对 $s_{i,j} = 1$ 的位特殊处理，其余位直接取原值。

发现 $\text{or}$ 相关的操作非常不好搞，只能考虑从另一些角度去考虑。

把每一位拆开看都是一个向量 $c_i \in \{0, 1\}^{len}$，设选择取反的数构成的向量为 $s \in \{0, 1\}^m$。

那么第 $i$ 位结果为 $0$ 当且仅当 $c_i = s$，$c_i$ 共有 $\text{popcount}(s_i)$ 个，而 $s$ 有 $2^{len}$ 种取值，当 $2^{len} > \text{popcount}(s_i)$ 时至少有一个 $s$ 满足任意一位均有 $c_i \neq s$，故当 $len > \log \log V \ge \log \text{popcount}(s_i)$ 时必定有答案，否则直接暴力做是 $O(len \times 2^{len}) = O(\log V \log \log V)$ 的。

总复杂度为 $O(q (\log n + \log V \log\log V))$，空间只需要一颗线段树是线性的。

二合一想清楚非常好些，我把两颗线段树拼一起不到 2kb。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
using ui = unsigned;
const ui N = 5e5 + 10;
ui t, n, q, a[N], tr[N << 2], b[N];
unsigned long long ans;
struct no{ui id, l, r, s, res;};
vector<no> qu[40];
#define ls x << 1
#define rs x << 1 | 1
inline void get(ui& x, ui y, ui z) {t & 1 ? x = y & z : x = y | z;}
void build(ui x, ui l, ui r) {
    if (l == r) return tr[x] = a[l], void();
    ui mid = l + r >> 1;
    build(ls, l, mid), build(rs, mid + 1, r), get(tr[x], tr[ls], tr[rs]);
}
ui query(ui x, ui l, ui r, ui ql, ui qr) {
    if (ql <= l && r <= qr) return tr[x];
    ui mid = l + r >> 1, res = t & 1 ? UINT_MAX : 0;
    if (ql <= mid) get(res, res, query(ls, l, mid, ql, qr));
    if (qr > mid) get(res, res, query(rs, mid + 1, r, ql, qr));
    return res;
}

int main() {
    cin.tie(0) -> ios::sync_with_stdio(false);
    cin >> t >> n >> q;
    for (ui i = 1; i <= n; i++) cin >> a[i];
    if (t == 1) {
        build(1, 1, n), memcpy(b + 1, a + 1, n << 2);
        for (ui i = 1, l, r, s; i <= q; i++) {
            cin >> l >> r >> s;
            if (!s) ans += 1ull * i * query(1, 1, n, l, r);
            else qu[__lg(s)].push_back({i, l, r, s, query(1, 1, n, l, r)});
        }
        for (ui i = 31; ~i; i--) {
            for (ui j = 1; j <= n; j++) a[j] = a[j] >> i & 1 ? a[j] : ~a[j];
            build(1, 1, n), memcpy(a + 1, b + 1, n << 2);
            for (no& v : qu[i]) ans += 1ull * v.id * ((v.res & ~v.s) | (query(1, 1, n, v.l, v.r) & v.s));
        }
    } else {
        build(1, 1, n);
        for (ui p = 1, l, r, x; p <= q; p++) {
            cin >> l >> r >> x;
            if (r - l > 4) ans += 1ull * p * (query(1, 1, n, l, r) | x);
            else {
                ui le = r - l + 1, mx = 0;
                for (ui i = 0, now = 0; i < 1 << le; mx = max(mx, now), now = 0, i++)
                    for (ui j = 0; j < le; j++) now |= (i >> j & 1 ? (a[j + l] ^ x) : a[j + l]);
                ans += 1ull * p * mx;
            }
        }
    }
    cout << ans << '\n';
    return 0;
}
```
