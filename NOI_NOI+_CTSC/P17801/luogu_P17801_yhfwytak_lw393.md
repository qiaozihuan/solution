先用 $1,3$ 两个约束条件将条件变为 $a_i\in[1,b_i]$。

考虑钦定出现 $k$ 个连续非严格递增段的方案数是 $G_k$，通过二项式反演可以快速求得答案。

这个时候考虑怎么求 $G_k$，然后你可以去考虑钦定这个非严格递增段的区间，我们假设 $[l,r]$ 是一段非严格递增段的方案数是 $f_{l,r}$，那很容易得到 $g_{i,j}$ 表示前 $i$ 个数分出了 $j$ 个段的方案数。

这个时候只需要考虑求出 $f_{l,r}$。

这个时候需要 $a_l\le a_{l+1}\le a_{l+2}\le\cdots\le a_r$，还是考虑容斥求出 $f_{l,r}$，我们先直接无脑填 $a_l$，但是会出现 $a_l>a_{l+1}$，去掉了以后发现多去除了 $a_l>a_{l+1}>a_{l+2}$……

我们就可以做以下刻画：我们先假设 $[l,r]$ 形如 $a_l>a_{l+1}>a_{l+2}>\cdots>a_k(k\le r)$ 然后拼接上后面一段 $[k+1,r]$ 的非严格递增区间，先不管 $a_{k},a_{k+1}$ 的大小关系。它的的方案数是 $\binom{\min_{i=l}^r b_i}{k-l+1}\times g_{k+1,r}$，根据上面的推导，就有容斥系数是 $(-1)^{k-l}$。

我们就做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 998244353;

int fast_power(int a, int b) {
	int ans = 1;
	while(b) {
		if(b & 1) ans = ans * a % mod;
		a = a * a % mod; b >>= 1;
	}
	return ans;
}

void solve() {
	int n, m, v; cin >> n >> m >> v;
	vector<int> a(n + 1), b(n + 1, v), inv(n + 1);
	for(int i = 1; i <= m; i++) {
		int x, y; cin >> x >> y;
		b[x] = min(b[x], y);
	}
	for(int i = 1; i <= n; i++) inv[i] = fast_power(i, mod - 2);
	vector<vector<int> > f(n + 2, vector<int>(n + 2)), g(n + 2, vector<int>(n + 2)), C(n + 2, vector<int>(n + 2));
	for(int i = C[0][0] = 1; i <= n; i++)
		for(int j = C[i][0] = 1; j <= i; j++)
			C[i][j] = (C[i - 1][j] + C[i - 1][j - 1]) % mod;
	for(int r = 1; r <= n; r++) {
		g[r + 1][r] = 1; int minn = v;
		for(int l = r; l >= 1; l--) {
			minn = min(minn, b[l]);
			int C = 1;
			for(int k = 1; k <= min(minn, r - l + 1); k++) {
				(C *= (minn - k + 1) * inv[k] % mod) %= mod;
				if(k & 1) (g[l][r] += C * g[l + k][r] % mod) %= mod;
				else (g[l][r] += mod - C * g[l + k][r] % mod) %= mod;
			}
		}
	} f[0][0] = 1;
	for(int i = 1; i <= n; i++)
		for(int j = 1; j <= i; j++)
			for(int k = j; k <= i; k++)
				(f[i][j] += f[k - 1][j - 1] * g[k][i] % mod) %= mod;
	vector<int> ans(n + 1);
	for(int i = 1; i <= n; i++) {
		ans[i] = f[n][i];
		for(int j = 1; j < i; j++)
			(ans[i] += mod - C[n - j][i - j] * ans[j] % mod) %= mod;
		cout << ans[i] << " \n"[i == n];
	}
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen(".in", "r", stdin);
	//   freopen(".out", "w", stdout);
	// #endif
	int t = 1;
	cin >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```
