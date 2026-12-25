~~一眼题，哪来的紫？~~

场上几分钟切了，但是因为一些诡异的地方饭堂导致被卡常了。

首先求出 $(G^d)_{u,v}$ 表示 $u$ 到 $v$ 随便走，走恰好 $d$ 条边的路径数，考虑什么样的路径是非法的：在 $u$ 处走了一些边最终回到 $u$，然后从 $u$ 走一条**合法路径**到达 $v$，最后再从 $v$ 走了一些边最终回到 $v$。

但这样的路径会被减两次：从 $u$ 随意走到 $v$，再从 $v$ 随意走回 $u$，最后再从 $u$ 走一条**合法路径**到达 $v$，这样的路径的条数是容易求的，加回来便是。

设答案为 $H_{d,u,v}$，那么有：
$$
H_{d,u,v}=(G^d)_{u,v}-\sum_{i=1}^{d-1}H_{d-i,u,v}\color{red}\sum_{j=0}^i(G^j)_{u,u}(G^{i-j})_{v,v}\color{#333333}+\sum_{i=1}^{d-1}H_{d-i,u,v}\color{blue}\sum_{j=0}^i(G^j)_{u,v}(G^{i-j})_{v,u}
$$
红色和蓝色的求和式均可以预处理，时间复杂度为 $\mathcal O(dn^3+d^2n^2+q)$，不懂开 $10$ 秒钟是干嘛的。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
constexpr int N = 105, D = 51;
int n, m, _, q, G[D][N][N], H[D][N][N], M[D][N][N], R[D][N][N];
struct { ll m, p; void init(int P) { p = P, m = ((__int128)1 << 64) / p; } int operator()(ll x) { return x - ((__int128)x * m >> 64) * p; } } Mod;
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> m >> _; const int mod = _; Mod.init(mod);
	for (int i = 1, u, v; i <= m; i++) cin >> u >> v, G[1][u][v] = H[1][u][v] = 1;
	for (int i = 1; i <= n; i++) G[0][i][i] = 1;
	for (int i = 1; i <= n; i++) for (int j = 1; j <= n; j++) M[0][i][j] = 1;
	for (int d = 2; d < D; d++) {
		for (int i = 1; i <= n; i++) for (int k = 1; k <= n; k++) for (int j = 1; j <= n; j++) G[d][i][k] += G[1][j][k] ? G[d - 1][i][j] : 0, G[d][i][k] -= -(G[d][i][k] >= mod) & mod;
		for (int i = 1; i <= n; i++) for (int j = 1; j <= n; j++) for (int k = 0; k <= d; k++) M[d][i][j] = Mod(M[d][i][j] + (ll)G[k][i][i] * G[d - k][j][j]);
		for (int i = 1; i <= n; i++) for (int j = 1; j <= n; j++) for (int k = 1; k < d; k++) R[d][i][j] = Mod(R[d][i][j] + (ll)G[k][i][j] * G[d - k][j][i]);
		for (int i = 1; i <= n; i++) for (int j = 1; j <= n; j++) if (i != j) {
			H[d][i][j] = G[d][i][j];
			for (int k = 1; k < d; k++) H[d][i][j] = Mod(H[d][i][j] - (ll)H[k][i][j] * M[d - k][i][j]);
			for (int k = 1; k < d; k++) H[d][i][j] = Mod(H[d][i][j] + (ll)H[k][i][j] * R[d - k][i][j]);
		}
	} cin >> q;
	for (int i = 1, u, v, d; i <= q; i++) cin >> u >> v >> d, cout << (H[d][u][v] % mod + mod) % mod << '\n';
}
```
