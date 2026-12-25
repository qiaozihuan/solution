雪豹书上的原来是这个题吗。

发现合法连通块一定长的是凸多边形，数据范围很小，考虑直接维护，$f_{i,l,r,0/1,0/1}$ 表示第 $i$ 行选在 $[l,r]$，且左端处于伸/缩，右端处于伸/缩。

转移能二维前缀和优化。


```cpp
#include <bits/stdc++.h>
using namespace std;

#define QwQ01AwA return 0
#define ll long long
#define look_time cerr << 1.0 * clock() / CLOCKS_PER_SEC << '\n'
template <typename T> void ckmax(T &x, const T y) {x = max(x, y);}
template <typename T> void ckmin(T &x, const T y) {x = min(x, y);}

const int N = 155;
const int mod = 1e9 + 7;
int n, cnt[N]; string s;
ll f[N][N][N][2][2];
ll qsum(int i, int x1, int x2, int y1, int y2, int p, int q) {
	return ((f[i][x2][y2][p][q] - f[i][x1 - 1][y2][p][q] - f[i][x2][y1 - 1][p][q] + f[i][x1 - 1][y1 - 1][p][q]) % mod + mod) % mod;
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n;
	int ans = 0;
	for (int i = 1; i <= n; i++) {
		cin >> s; s = " " + s;
		for (int j = 1; j <= n; j++) cnt[j] = cnt[j - 1] + (s[j] == 'G');
		for (int l = 1; l <= n; l++) {
			for (int r = l; r <= n; r++) {
				if (cnt[r] - cnt[l - 1] != r - l + 1) continue;
				f[i][l][r][1][1] = (qsum(i - 1, l, r, l, r, 1, 1) + 1) % mod;
				f[i][l][r][1][0] = (qsum(i - 1, l, r, r + 1, n, 1, 1) + qsum(i - 1, l, r, r, n, 1, 0)) % mod;
				f[i][l][r][0][1] = (qsum(i - 1, 1, l - 1, l, r, 1, 1) + qsum(i - 1, 1, l, l, r, 0, 1)) % mod;
				f[i][l][r][0][0] = (qsum(i - 1, 1, l - 1, r + 1, n, 1, 1) + qsum(i - 1, 1, l - 1, r, n, 1, 0) + qsum(i - 1, 1, l, r + 1, n, 0, 1) + qsum(i - 1, 1, l, r, n, 0, 0)) % mod;
				for (int p = 0; p < 2; p++) {
					for (int q = 0; q < 2; q++) {
						ans = (ans + f[i][l][r][p][q]) % mod;
					}
				}
				// cerr << l << ' ' << r << ' ' << f[i][l][r][1][1] << ' ' << f[i][l][r][1][0] << ' ' << f[i][l][r][0][1] << ' ' << f[i][l][r][0][0] << '\n'; 
			}
		}
		// cerr << ans << '\n';
		for (int p = 0; p < 2; p++) {
			for (int q = 0; q < 2; q++) {
				for (int l = 1; l <= n; l++) {
					for (int r = 1; r <= n; r++) {
						f[i][l][r][p][q] = (f[i][l][r][p][q] + f[i][l][r - 1][p][q]) % mod;
					}
				}
				for (int l = 1; l <= n; l++) {
					for (int r = 1; r <= n; r++) {
						f[i][l][r][p][q] = (f[i][l - 1][r][p][q] + f[i][l][r][p][q]) % mod;
					}
				}
			}
		}
	}
	cout << ans << '\n';
	QwQ01AwA;
}
```
