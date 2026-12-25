题解区没有人讲清状态转移方程.jpg

题目中给的关系很像一棵树，考虑建出这个完全二叉树，看到数据范围于是考虑 ``DP``。

显然，设 $f_{u,k,0/1/2}$ 表示以 $u$ 为根的子树中，[没有考虑任何子树/考虑了左子树/都考虑了]，$u$ 排名为 $k$ 的方案数，显然有 $f_{u, 1, 0} = 1$。

接下来考虑如何转移左子树，设左子树为 $v$。

枚举一个 $i$ 表示 $u$ 在已计算答案部分的排名，枚举一个 $j$ 表示 $v$ 在其子树内的排名。对于 $h_u < h_v$ 的情况，则 $u$ 在 $v$ 子树中不可能排到第 $j$ 名以及第 $j$ 名后面（因为第 $j$ 名是 $v$，$h_u < h_v$）。

再枚举一个 $k$ 表示将 $v$ 计入答案后 $u$ 的排名。如果 $u$ 的值小于 $v$ 子树中所有节点的值，那么 $k=i$，另一个极端情况是：在 $v$ 子树中比 $v$ 小的 $j-1$ 个节点的权值全部比 $u$ 的权值小。此时 $k$ 的值为 $i+j-1$。

枚举完 $i,j,k$ 后，我们就知道 $u$ 子树内（不算 $v$）有 $i-1$ 个比 $u$ 小，$v$ 子树内有 $k - i$ 个，下面来讨论这些节点的方案数。我们发现，$u$ 中 $i-1$ 个节点各自的顺序和 $v$ 中 $k-i$ 个节点各自的顺序其实已经确定好了，就是它们之间的顺序没有确定好。如果我们从合并后前的 $k-1$ 空位中选 $i-1$ 个给 $u$ 子树中比 $u$ 小的那些，那么我们发现剩下 $k-i$ 个空位是留给 $v$ 子树中的，它们的顺序已经确定好了，直接按顺序填入即可，所以前 $k - 1$ 个安排的方案数就是 $C_{k-1}^{i-1}$。

那么在 $i$ 后面的那些节点安排的方案数也同理，方案数为 $C _ {sz_u + sz_v - k} ^ {sz_u - i}$，其中 $sz_u-i$ 是 $u$ 子树中（不算 $v$）比 $u$ 小的节点数量。

故转移方程为 $f_{u,k,1} +  C _ {k-1} ^ {i-1} \times C _ {sz_u + sz_v - k} ^ {sz_u-i} \times f_{u, i, 1}\times f_{v,j,2} \to f_{u,k,1}$。

$h_u>h_v$ 时同理，只不过 $k$ 的循环范围变为了 $[i+j,i+sz_v]$。

另一个子树也同理。

talk is cheap, show me the code:


```cpp
#include <bits/stdc++.h>
#define int long long
#define For(i, a, b) for (int i = (a); i <= (b); i ++)
#define foR(i, a, b) for (int i = (a); i >= (b); i --)
using namespace std;
int n;
int f[101][101][3];
int sz[101], fac[201], inv[201];
char s[101];
const int mod = 1000000007;
int q_pow (int x, int y) {
	if (y == 0) return 1;
	if (y & 1) return x * q_pow (x * x % mod, y >> 1) % mod;
	return q_pow (x * x % mod, y >> 1);
}
int C (int n, int m) {return fac[n] * inv[m] % mod * inv[n - m] % mod;}
void dfs (int u) {
	sz[u] = 1;
	f[u][1][0] = 1;
	if (2 * u > n) {
		f[u][1][2] = 1;
		return;
	}
	dfs (2 * u);
	if (s[2 * u] == '<') {
		int v = 2 * u;
		For (i, 1, sz[u]) For (j, 1, sz[2 * u]) For (k, i, i + j - 1)
			f[u][k][1] = (f[u][k][1] + C (k - 1, i - 1) * C (sz[u] + sz[v] - k, sz[u] - i) % mod * f[u][i][0] % mod * f[v][j][2] % mod) % mod;
	} else {
		int v = 2 * u;
		For (i, 1, sz[u]) For (j, 1, sz[2 * u]) For (k, i + j, i + sz[v])
			f[u][k][1] = (f[u][k][1] + C (k - 1, i - 1) * C (sz[u] + sz[v] - k, sz[u] - i) % mod * f[u][i][0] % mod * f[v][j][2] % mod) % mod;
	}
	sz[u] += sz[2 * u];
	if (2 * u + 1 > n) {
		For (i, 0, 100) f[u][i][2] = f[u][i][1];
		return;
	}
	dfs (2 * u + 1);
	if (s[2 * u + 1] == '<') {
		int v = 2 * u + 1;
		For (i, 1, sz[u]) For (j, 1, sz[v]) For (k, i, i + j - 1)
			f[u][k][2] = (f[u][k][2] + C (k - 1, i - 1) * C (sz[u] + sz[v] - k, sz[u] - i) % mod * f[u][i][1] % mod * f[v][j][2] % mod) % mod;
	} else {
		int v = 2 * u + 1;
		For (i, 1, sz[u]) For (j, 1, sz[v]) For (k, i + j, i + sz[v])
			f[u][k][2] = (f[u][k][2] + C (k - 1, i - 1) * C (sz[u] + sz[v] - k, sz[u] - i) % mod * f[u][i][1] % mod * f[v][j][2] % mod) % mod;
	}
	sz[u] += sz[2 * u + 1];
}
void init () {
	fac[0] = 1;
	For (i, 1, 200) fac[i] = fac[i - 1] * i % mod;
	inv[200] = q_pow (fac[200], mod - 2);
	foR (i, 199, 0) inv[i] = inv[i + 1] * (i + 1) % mod;
}
void solve () {
	init ();
	scanf ("%d%s", &n, s + 2);
	dfs (1);
	int ans = 0;
	For (i, 1, n) ans = (ans + f[1][i][2]) % mod;
	cout << ans;
}
signed main () {
	int _ = 1;
//	cin >> _;
	while (_ --) {
		solve ();
		cout << '\n';
	}
	return 0;
}

```
