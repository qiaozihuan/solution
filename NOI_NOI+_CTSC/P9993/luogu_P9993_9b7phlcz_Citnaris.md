### 思路

如果没有小于等于 $x$ 的限制，那么就是经典的线段树 3 套路。如果仅仅是查询区间小于 $x$，就是 LOJ 数列分块入门 3，那么考虑将两题拼接起来。

对原序列 $a$ 分块，记 $b$ 为每块内从小到大排序后的结果，$bel$ 为每个位置属于哪个块，$lazy$ 为每块的懒标记，$maxlazy$ 为每块从上次重构到现在的最大 $lazy$ 值，$c$ 表示从开始到上次重构每个位置的历史最大值，$d$ 表示按排完序后的顺序块内的前缀最大 $c$ 值。

* 修改

散块：更新对应位置，注意到此时块内的相对大小关系可能发生改变，所以进行重构。

整块：整体加 $x$ 相对大小关系不发生改变，故只需要 $lazy\leftarrow lazy + x, maxlazy\leftarrow \max\{maxlazy, lazy\}$ 即可。

* 查询

记答案为 $ans$，初始时赋值 $ans\leftarrow -10^{18}$ 以便后续操作。

散块：判断每个位置是否小于 $x$，如果是的话，$ans\leftarrow \max\{ans, {a_i+maxlazy_{bel_i}}, c_i\}$。

整块：设当前块为 $s$，在 $b$ 上二分得到最后一个小于 $x$ 的位置，记为 $p$，那么 $ans\leftarrow\max\{ans, d_p, b_p + maxlazy_s\}$。

* 重构

先将块内每个 $c_i\leftarrow\max\{c_i, a_i+maxlazy_{bel_i}\}$，随后对于每个 $a_i\leftarrow a_i+lazy_{bel_i}, b_i\leftarrow a_i$，对 $b$ 排序后更新 $d$ 数组，$lazy, maxlazy\leftarrow 0$。

### 时间复杂度

取 $B = \sqrt n$，总复杂度为 $\Theta (n\sqrt n\log (\sqrt n))$，可以通过。

### 代码

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int NR = 5e5 + 5;

int n, q, B, a[NR], bel[NR], bl[NR], br[NR], md[NR], c[NR], d[NR], lazy[NR], mxlazy[NR];
pair < int, int > b[NR];

inline void upd(int l, int r) {
	for (int i = l; i <= r; ++i) c[i] = max(c[i], a[i] + mxlazy[bel[i]]);
}

inline void rebuild(int l, int r) {
    for (int i = l; i <= r; ++i) a[i] += lazy[bel[l]], b[i] = make_pair(a[i], i);
    sort(b + l, b + r + 1);
    for (int i = l, j; i <= r; ++i) j = b[i].second, d[i] = c[j]; 
    for (int i = l + 1; i <= r; ++i) d[i] = max(d[i], d[i - 1]);
	lazy[bel[l]] = mxlazy[bel[l]] = 0;
} 

signed main() {
	ios :: sync_with_stdio(false), cin.tie(0);
	cin >> n >> q, B = sqrt(n);
	for (int i = 1; i <= n; ++i) cin >> a[i], bel[i] = (i - 1) / B, md[i] = (i - 1) % B, c[i] = -1e18;
	for (int i = 0; i <= bel[n]; ++i) bl[i] = i * B + 1, br[i] = min(n, (i + 1) * B);
	for (int i = 1; i <= n; i += B) upd(bl[bel[i]], br[bel[i]]), rebuild(bl[bel[i]], br[bel[i]]);
    while (q --) {
        int op, l, r, x; cin >> op >> l >> r >> x;
        if (op == 1) {
        	int L = bl[bel[l]], R = br[bel[l]], flg = 0;
        	if (l <= r && md[l]) upd(L, R), flg = 1;
            for (; l <= r && md[l]; ++l) a[l] += x;
            if (flg) rebuild(L, R);
            for (; l + B - 1 <= r; l += B) lazy[bel[l]] += x, mxlazy[bel[l]] = max(mxlazy[bel[l]], lazy[bel[l]]);
            L = bl[bel[l]], R = br[bel[l]], flg = 0;
			if (l <= r) upd(L, R), flg = 1;
            for (; l <= r; ++l) a[l] += x;
            if (flg) rebuild(L, R);
        }
        else {
        	int ans = -1e18;
            for (; l <= r && md[l]; ++l) 
			    if (a[l] + lazy[bel[l]] < x) ans = max(ans, max(c[l], a[l] + mxlazy[bel[l]]));
            for (; l + B - 1 <= r; l += B) {
            	int p = lower_bound(b + l, b + l + B, make_pair(x - lazy[bel[l]], 0ll)) - b - 1;
                if (p >= l) ans = max(ans, max(d[p], b[p].first + mxlazy[bel[l]]));
			}
            for (; l <= r; ++l) 
			    if (a[l] + lazy[bel[l]] < x) ans = max(ans, max(c[l], a[l] + mxlazy[bel[l]]));
            if (ans == -1e18) cout << "-inf\n";
			else cout << ans << '\n';
        }
    }
	return 0;
}
```
