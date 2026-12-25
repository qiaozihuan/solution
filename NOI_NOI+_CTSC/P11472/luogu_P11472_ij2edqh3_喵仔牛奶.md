# Solution

二分答案 $k$，问题变为求一个集合 $S$，满足 $\bigoplus_{i\in S}x_i\ge k$，且 $\bigoplus_{i\in S}y_i$ 最大。

问题变为 [AT_abc249_g [ABC249G] Xor Cards](https://www.luogu.com.cn/problem/AT_abc249_g)，简述一下做法。

将 $(x_i,y_i)$ 作为 $y_i\times2^{31}+x_i$ 插入线性基，线性基里的 $\mathcal{O}(\log V)$ 个数可以表示出原序列任意的数，只保留这些数答案不变。将这些数还原回 $(x_i,y_i)$，得到了新的序列。于是我们花费了 $\mathcal{O}(n\log V)$ 的时间，将 $n$ 缩小到了 $\mathcal{O}(\log V)$。

首先，如果 $x_i$ 的最大异或和 $<k$，那么无解。

可以发现，$y_i$ 最高位互不相同。将 $(x_i,y_i)$ 按 $y_i$ 从大到小排序，每次贪心判断能否取。具体地，维护当前 $x_i,y_i$ 的异或和 $sm,rs$，处理出 $[i+1,n]$ 的线性基 $B$：
- $sm$ 在 $B$ 中异或最终不可以 $\ge k$，那么取；
- 如果 $rs\oplus y_i>rs$ 且 $sm\oplus x_i$ 在 $B$ 中异或最终可以 $\ge k$，那么取；
- 否则不取。

在二分外处理出 $\mathcal O(\log V)$ 个有用的数、处理出后缀线性基。复杂度 $\mathcal O(n\log V+\log^3V)$。

# Code

```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
#define SZ(x) (int)(x).size()
#define ALL(x) (x).begin(), (x).end()
using namespace std;
namespace Milkcat {
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 1e6 + 5, P = 62;
	struct LBase {
		LL b[P + 1]; LBase() { clear(); } void clear() { mems(b, 0); }
		int ins(LL x) { DEP(i, P, 0) if (x >> i & 1) if (b[i]) x ^= b[i]; else return b[i] = x, i; return 0; }
		LL ask(LL x) { DEP(i, P, 0) x = max(x, x ^ b[i]); return x; }
	} C, B[P + 5];
	LL n, m, x, a[N], b[N];
	vector<pii> s;
	bool chk(LL k) {
		if (B[0].ask(0) < k) return 0;
		LL rs = 0, sm = 0;
		REP(i, 0, m) {
			auto [x, y] = s[i];
			int c1 = (B[i + 1].ask(sm ^ y) >= k), c2 = (B[i + 1].ask(sm) >= k);
			if ((c1 && (rs ^ x) > rs) || !c2) rs ^= x, sm ^= y;
		}
		return (rs >= k);
	}
	int main() {
		cin >> n, s.clear(), C.clear();
		REP(i, 1, n) cin >> a[i];
		REP(i, 1, n) cin >> b[i];
		REP(i, 1, n) C.ins(b[i] << 31 | a[i]);
		REP(i, 0, P) {
			LL x = C.b[i];
			if (x > 0) s.pb(x >> 31, x & ((1 << 31) - 1));
		}
		sort(ALL(s), greater<pii>()), m = SZ(s) - 1;
		DEP(i, m, 0) B[i] = B[i + 1], B[i].ins(s[i].se);
		LL l = 0, r = 3e9;
		while (l <= r) {
			LL m = (l + r) >> 1;
			if (chk(m)) l = m + 1;
			else r = m - 1;
		}
		cout << r << '\n';
		REP(i, 0, m) B[i].clear();
		return 0;
	}
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int T = 1; cin >> T;
	while (T --) Milkcat::main();
	return 0;
}
```
