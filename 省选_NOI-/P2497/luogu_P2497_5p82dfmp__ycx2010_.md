### 思路

容易列出 $O(n^2)$ 的 dp 式子，设 $dp_i$ 表示在前 $i$ 个基站中选，使得 $i$ 号基站接收到信号

$$dp_i = \min_{j < i}\\{ dp_j + \frac{x_i - x_j}{2\sqrt{r_j}}\\} + v_i$$

换一个角度，用 $j$ 来更新 $i$，则

$$dp_i - v_i = \frac{1}{2\sqrt{r_j}}x_i + dp_j - \frac{x_j}{2\sqrt{r_j}}$$

于是这个式子变为横坐标为 $x_i$，纵坐标为 $dp_i-v_i$ 的一次函数，每次要求的是横坐标为 $x_i$ 的最小的纵坐标，于是就可以用李超线段树解决。

### 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
#define db double
#define INF 1e18
#define M 1e12

using namespace std;

const int N = 1e7 + 10;

class LICHAO_SGT {
	protected :
		int cnt, tot = 1, root = 1;
		db b[N], slope[N];
		int ls[N], rs[N], mvp[N];
		db calc(db x, int k) {
			if (!k) return INF;
			return b[k] + x * slope[k];
		} bool cmp2(ll k, int x, int y) {
			db xx = calc(k, x), yy = calc(k, y);
			if (xx < yy || (xx == yy && x < y)) return true;
			return false;
		} void upd(int &u, ll l, ll r, int k) {
			if (!u) u = ++ tot;
			ll mid = l + r >> 1;
			if (mvp[u] == k) return;
			if (cmp2(mid, k, mvp[u])) swap(mvp[u], k);
			if (cmp2(l, mvp[u], k) && cmp2(r, mvp[u], k)) return;
			if (cmp2(l, k, mvp[u])) upd(ls[u], l, mid, k);
			else upd(rs[u], mid + 1, r, k);
		} int query(int u, ll l, ll r, int x) {
			if (!u) return 0;
			if (l == r) return mvp[u];
			ll mid = l + r >> 1;
			int k;
			if (x <= mid) k = query(ls[u], l, mid, x);
			else k = query(rs[u], mid + 1, r, x);
			return cmp2(x, mvp[u], k) ? mvp[u] : k;
		}
	public :
		db qry(db x) {
			return calc(x, query(1, 1, M, x));
		} void insert(db d, db s) {
			slope[++ cnt] = d, b[cnt] = s;
			upd(root, 1, M, cnt);
		}
} T;

int main() {
	int n;
	ll m;
	scanf("%d%lld", &n, &m);
	vector<ll> x(n + 1);
	vector<int> r(n + 1), v(n + 1);
	vector<db> dp(n + 1);
	for (int i = 1; i <= n; i ++ ) scanf("%lld%d%d", &x[i], &r[i], &v[i]);
	dp[1] = v[1];
	T.insert(1.0 / (2 * sqrt((db)r[1])), dp[1] - x[1] * 1.0 / (2 * sqrt((db)r[1])));
	for (int i = 2; i <= n; i ++ ) {
		dp[i] = T.qry(x[i]) + v[i];
		T.insert(1.0 / (2 * sqrt((db)r[i])), dp[i] - x[i] * 1.0 / (2 * sqrt((db)r[i])));
	}
	db ans = INF;
	for (int i = 1; i <= n; i ++ )
		if (x[i] + r[i] >= m)
			ans = min(ans, dp[i]);
	printf("%.3lf", ans);
	return 0;
}
```
