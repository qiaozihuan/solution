考虑逐位确定答案。二分答案。现在我们需要判断，答案的第 $i$ 位能否 $\le c$。

先把所有串连起来得到一个大串 $S$。

设 $f_{i,j}$ 表示 $S_j$ 能否作为答案的第 $i$ 位。对于所有 $S_j \le c$ 的位置 $j$，如果 $f_{i-1,j-1}$ 是 1，或者 $f_{i-1,p}$（其中 $p$ 是 $j$ 所在段的上一段中的任意一个位置）是 1，那么 $f_{i,j}$ 就是 1。

如果存在 $f_{i,j}=1$，且 $j$ 后面的位置能再放下 $k-i$ 个数，$c$ 就是合法的。

复杂度 $\mathcal O(k |S| \log |\Sigma|)$，其中 $|\Sigma|=26$。

:::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 4010;

int n, k;
string s;
int p[N];
bool f[N][N], g[N];

bool chk(int x, char mid) {
	g[0] = x == 1;
	for (int i = 1; i <= n; ++ i ) {
		for (int j = p[i]; j < p[i + 1]; ++ j ) {
			f[x][j] = 0;
			if (s[j] <= mid) {
				if (j > p[i]) f[x][j] |= f[x - 1][j - 1];
				f[x][j] |= g[i - 1];
			}
		}
		g[i] = 0;
		for (int j = p[i]; j < p[i + 1]; ++ j ) {
			g[i] |= f[x - 1][j];
		}
	}
	
	bool res = 0;
	for (int i = 1; i <= n; ++ i )
		for (int j = p[i]; j < p[i + 1]; ++ j ) {
			if (f[x][j]) {
				if (n - i <= k - x && k - x <= s.size() - 1 - j) {
					res = 1;
				} else {
					f[x][j] = 0;
				}
			}
		}
	return res;
}

signed main() {
	cin >> n >> k;
	p[1] = 0;
	for (int i = 1; i <= n; ++ i ) {
		string c;
		cin >> c;
		p[i + 1] = p[i] + c.size();
		s += c;
	}
	
	for (int i = 1; i <= k; ++ i ) {
		char lo = 'a', hi = 'z', res = 'A';
		while (lo <= hi) {
			char mid = lo + hi >> 1;
			if (chk(i, mid)) {
				res = mid;
				hi = mid - 1;
			} else {
				lo = mid + 1;
			}
		}
		assert(res != 'A');
		chk(i, res);
		cout << res;
	}
	
	return 0;
}
```
