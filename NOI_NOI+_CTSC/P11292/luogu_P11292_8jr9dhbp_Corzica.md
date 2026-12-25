我们可以先把平方拆开，转化为求两条同色的链的对数。

考虑一对的同色链的贡献，显然它的贡献为 $k^{\text{未被任意一条链的点数}}$。直接状压，复杂度 $O(n^3l2^n)$。

可以考虑按照拓扑序转移，每一次转移拓扑序小的，可以方便的计算未被选过的点个数，复杂度 $O(n^3l^2)$。

考虑二项式反演，我们设 $h_{i,p,q,k}$ 表示最后一次钦定的重合在 $i$，两条链长度分别为 $p$、$q$，重合次数为 $k$ 的方案数。转移可以枚举下一个点和两个长度进行转移。

需要额外预处理出 $f_{i,j,k}$ 表示从 $i$ 到 $j$ 长度为 $k$ 的路径的个数。还有 $beg_{i,j}$ 和 $end_{i,j}$ 分别表示以 $i$ 为开头的链的个数和以 $j$ 为结尾的链的个数。

直接转移复杂度 $O(n^2l^5+n^3l)$，但是可以分步转移 $p$ 和 $q$，优化到 $O(n^2l^4+^3l)$。

我们设 $g_{i,p,q,k}$ 表示恰好为 $k$ 次时的答案，$G_k$ 表示所有 $g_{*,*,*,k}$ 的和，类似的定义 $H_k$。有：
$$
   G_k=\sum_{i\geq k} H_i \times C_{i}^{k}\times (-1)^{i-k}
$$
$$
   ans=\sum_{i} G_i \times k^{n-2l+i+1}
$$

把式 1 带入式 2，得：
$$
   ans=\sum_{i}k^{n-2l+i+1}\sum_{j\geq i} H_j \times C_{j}^{i}\times (-1)^{j-i} 
$$
$$
   ans=k^{n-2l+1}\sum_{i}\sum_{j\geq i} H_j \times C_{j}^{i}\times (-1)^{j-i}\times k^i
$$
调换枚举顺序：
$$
   ans=k^{n-2l+1}\sum_{j} H_j \sum_{i\leq j} C_{j}^{i}\times (-1)^{j-i}\times k^i
$$
发现最后面的形式是一个二项式定理，得到：
$$
   ans=k^{n-2l+1}\sum_{j} H_j(k-1)^j
$$

于是便去掉了 $k$ 那一维，复杂度 $O(n^3l+n^2l^3)$。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int id, n, K, l, m;
int f[21][305][305], beg[305][21], ed[305][21];
int g[305][21][21], h[305][21][21], tab[305], d[305], cnt, name[305];
vector<pair<int, int>> to[305];
queue<int> que;
const int mod = 998244353;
inline int ksm(int p, int q = mod - 2) {
	int base = 1;
	while (q) {
		if (q & 1)base = base * 1ll * p % mod;
		q >>= 1;
		p = p * 1ll * p % mod;
	}
	return base;
}
inline int read() {
	int x = 0, f = 1;
	char ch = getchar();
	while (ch < '0' || ch > '9') ch = getchar();
	if (ch == '-') f = -1, ch = getchar();
	while (ch >= '0' && ch <= '9') {
		x = x * 10 + ch - '0';
		ch = getchar();
	}
	return x * f;
}
inline void add(int &p, int q) {
	(p += q) >= mod ? p -= mod : 0;
}
signed main() {
//	ios::sync_with_stdio(0);
//	cin.tie(0);
//	cout.tie(0);
	int u, v;
	id = read(), n = read(), K = read(), l = read(), m = read();
	l--;
	int p, q, w;
	for (int i = 1; i <= m; i++) {
		p = read(), q = read(), w = read();
		d[q]++;
		to[p].push_back(make_pair(q, w));
	}
	for (int i = 1; i <= n; i++) {
		if (!d[i]) que.push(i);
	}
	while (que.size()) {
		int u = que.front();
		que.pop();
		tab[++cnt] = u;
		name[u] = cnt;
		for (pair<int, int> i : to[u]) {
			if (!(--d[i.first])) {
				que.push(i.first);
			}
		}
	}
	for (int i = 1; i <= n; i++) {
		int u = tab[i];
		for (pair<int, int>j : to[u]) {
			add(	f[1][i][name[j.first]], j.second);
		}
	}
	for (int i = 2; i <= l; i++) {
		for (int j = 1; j <= n; j++) {
			for (int k = j + 1; k <= n; k++) {
				if (! f[i - 1][j][k] ) continue;
				for (int p = k + 1; p <= n; p++) {
					if (!f[1][k][p]) continue;
					f[i][j][p] = (f[i][j][p] + f[i - 1][j][k] * 1ll * f[1][k][p]) % mod;
				}
			}
		}
	}
	for (int i = 1; i <= n; i++) {
		beg[i][0] = ed[i][0] = 1;
		for (int j = 1; j <= l; j++) {
			for (int k = 1; k < i; k++) {
				add(ed[i][j], f[j][k][i]);
			}
			for (int k = i + 1; k <= n; k++) {
				add(beg[i][j], f[j][i][k]);
			}
		}
	}
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j <= l	; j++) {
			if (!ed[i][j]) continue;
			for (int k = 0; k <= l; k++) {
				if (!ed[i][k] ) continue;
				g[i][j][k] = ed[i][j] * 1ll * ed[i][k] % mod * (K - 1) % mod;
			}
		}
	}

	for (int i = 1; i <= n; i++) {
		memset(h, 0, sizeof(h));
		for (int p = i + 1; p <= n; p++) {
			for (int j = 0; j <= l; j++) {
				for (int k = 0; k <= l; k++) {
					if (!g[i][j][k]) continue;
					for (int jj = j; jj <= l; jj++) {
						if (!f[jj - j][i][p]) continue;
						h[p][jj][k] = (h[p][jj][k] + g[i][j][k] * 1ll * f[jj - j][i][p]) % mod;
					}
				}
			}
		}
		for (int p = i + 1; p <= n; p++) {
			for (int j = 0; j <= l; j++) {
				for (int k = 0; k <= l; k++) {
					if (!h[p][j][k]) continue;
					for (int kk = k; kk <= l; kk++) {
						if (! f[kk - k][i][p]) continue;
						g[p][j][kk] = (g[p][j][kk] + h[p][j][k] * 1ll * f[kk - k][i][p] % mod * (K - 1) % mod) % mod;
					}
				}
			}
		}
	}
	int ans = 0;
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j <= l; j++) {
			for (int k = 0; k <= l; k++) {
				if (! g[i][j][k]) continue;
				ans = (ans + g[i][j][k] * 1ll * beg[i][l - j] % mod * beg[i][l - k]) % mod;
			}
		}
	}
	int all = 0;
	for (int i = 1; i <= n; i++) {
		add(all, beg[i][l]);
	}
	ans = (ans + all * 1ll * all) % mod;
	l++;
	if (n - 2 * l + 1 < 0) {
		ans = ans * 1ll * ksm(ksm(K, 2 * l - n - 1)) % mod;
	} else {
		ans = ans * 1ll * ksm(K, n - 2 * l + 1) % mod;
	}
	cout << ans << "\n";
}
```
