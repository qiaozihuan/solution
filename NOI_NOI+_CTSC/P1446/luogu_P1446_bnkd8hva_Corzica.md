显然，题中所给的洗牌就是一种置换，并且满足了运算封闭性和存在逆元。我们需要在单位元未加入洗牌集合中加入它，随后这个洗牌操作就是一个置换群。

根据Burnside定理，我们只需要求出每一种置换情况下的不动点的集合大小即可。

我们枚举每一种置换，如果一种方案是不动点，那么对应的环上的每一个点颜色应相同。可以dfs加背包dp解决。

时间复杂度是 $O(mn^3)$

```cpp
#include <bits/stdc++.h>
using namespace std;
int r, b, g, n, m, a[65][65], f[65][65][65], mod, vis[65], cnt, num[65], ans, sum[65];
inline int ksm(int p, int q) {
	int base = 1;
	while (q) {
		if (q & 1) base = base * p % mod;
		q >>= 1;
		p = p * p % mod;
	}
	return base;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> r >> g >> b >> m >> mod;
	n = r + b + g;
	bool flg = false;
	for (int i = 1; i <= m; i++) {
		bool fflg = true;
		for (int j = 1; j <= n; j++) {
			cin >> a[i][j];
			if (a[i][j] != j) fflg = false;
		}
		flg |= fflg;
	}
	if (!flg) {
		m++;
		for (int i = 1; i <= n; i++) {
			a[m][i] = i;
		}
	}
	for (int i = 1; i <= m; i++) {
		memset(vis, 0, sizeof(vis));
		memset(num, 0, sizeof(num));
		cnt = 0;
		for (int j = 1; j <= n; j++) {
			if (!vis[j]) {
				cnt++;
				int p = j;
				do {
					num[cnt]++;
					vis[p] = 1;
					p = a[i][p];
				} while (!vis[p]);
			}
		}
		memset(f, 0, sizeof(f));
		f[0][0][0] = 1;
		for (int j = 1; j <= cnt; j++) {
			sum[j] = sum[j - 1] + num[j];
		}
		for (int j = 1; j <= cnt; j++) {
//			cout << num[j] << " ";
			for (int p = 0; p <= r; p++) {
				for (int q = 0; q <= g; q++) {
					int w = sum[j - 1] - p - q;
					if (w < 0) continue;
					if (p + num[j] <= r) {
						f[j][p + num[j]][q] = (f[j][p + num[j]][q] + f[j - 1][p][q]) % mod;
					}
					if (q + num[j] <= g) {
						f[j][p][q + num[j]] = (f[j][p][q + num[j]] + f[j - 1][p][q]) % mod;
					}
					if (w + num[j] <= b) {
						f[j][p][q] = (f[j][p][q] + f[j - 1][p][q]) % mod;
					}
//					cout << p << " " << q << " " << j - 1 << " " << f[j - 1][p][q] << "[]\n";
				}
			}
		}
//		cout << f[cnt][r][g] << "==";
//		cout << "\n";
		ans = (ans + f[cnt][r][g]) % mod;
	}
	ans = ans * ksm(m, mod - 2) % mod;
	cout << ans;
}
```
