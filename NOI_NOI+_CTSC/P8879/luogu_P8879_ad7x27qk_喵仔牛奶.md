呜呜呜呜大佬们都好牛，我不会正解只能写个暴力了 QAQ

## Solution

注意到 $b_i(b_i-a_i)=(b_i^2-a_ib_i+\frac{1}{4}a_i)-\frac{1}{4}a_i=(b_i-\frac{1}{2}a_i)^2-\frac{1}{4}a_i$，而 $\frac{1}{4}a_i$ 是定值，只需要最小化 $\sum_{i=1}^{n}(b_i-\frac{1}{2}a_i)^2$。

直接保序回归即可。具体地，在值域上整体二分，每次求 $b_i\in\{m,m+\epsilon\}$ 时的答案，然后分成两段递归。注意本题次数为 $2$，$b_i$ 不一定等于某个 $a_i$，要在实数集上二分。

复杂度 $\mathcal O(n\log V)$。

## Code

```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define CUP(i, l, r) for (int i = (l); i < (r); ++ i)
#define CDW(i, r, l) for (int i = (r) - 1; i >= (l); -- i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
#define SZ(x) (int)(x).size()
#define ALL(x) (x).begin(), (x).end()
#define ppc(x) __builtin_popcount(x)
using namespace std;
namespace Milkcat {
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 1e6 + 5;
	const double eps = 1e-5;
	LL n, ct, a[N], s[N]; double rs, b[N];
	void slv(double L, double R, int l, int r) {
		if (l > r) return;
		if (R - L < eps) { REP(i, l, r) b[i] = L; return; }
		double m = (L + R) / 2, p = 1e18; int q = 0;
		REP(i, l - 1, r) {
			double w = m * m * (i - l + 1) + (m + eps) * (m + eps) * (r - i);
			w -= (s[i] - s[l - 1]) * m * 2 + (s[r] - s[i]) * (m + eps) * 2;
			if (w < p) p = w, q = i;
		}
		slv(L, m, l, q), slv(m, R, q + 1, r);
	}
	int main() {
		cin >> n;
		REP(i, 1, n) cin >> a[i], s[i] = s[i - 1] + a[i];
		slv(-1e3, 1e3, 1, n);
		REP(i, 1, n) rs += b[i] * (b[i] - a[i] * 2);
		cout << fixed << setprecision(10) << rs / 4 << '\n';
		return 0;
	}
}
int main() {
	cin.tie(0)->sync_with_stdio(0);
	int T = 1;
	while (T --) Milkcat::main();
	return 0;
}
```
