设计一个 dp：$f_{i,j,k}$ 表示当前位置在 $(i,j)$，还至少需要乘上 $k$ 可以 $\ge n$。这个时候是好转移的，而且 $k$ 的取值只有 $\sqrt n$ 种，于是 $rc\sqrt n$ 就对了。

接下来给出复杂度的证明：

我们只需要证明 $k$ 只有 $\sqrt n$ 种取值。

观察转移方程：

$$
\begin{aligned}
f_{i+1.j,\lceil\frac{k}{a_{i+1,j}}\rceil}&\gets f_{i+1.j,\lceil\frac{k}{a_{i+1,j}}\rceil}+f_{i,j,k}\\
f_{i+1.j,\lceil\frac{k}{a_{i,j+1}}\rceil}&\gets f_{i.j+1,\lceil\frac{k}{a_{i,j+1}}\rceil}+f_{i,j,k}
\end{aligned}
$$

我们定义不可重集合 $S=\{\left\lceil\dfrac{n}{i}\right\rceil \mid i\in\mathbb{N}^+\}$，假设对于某一处转移，有 $k\in S$。则结论是，被转移到的第三维 $\lceil\frac{k}{a_{i+1,j}}\rceil$ 同样属于 $S$。

这是一个经典结论：$\left[\dfrac a{bc}\right]=\left[\dfrac{\left[\frac ab\right]}{c}\right]$，其中 $a,b,c$ 为正整数，$[]$ 表示上取整和下取整中的一种。此处对上取整进行证明（贺自我的 [瞎证一个以前忘了证的东西](https://www.luogu.com.cn/blog/ternarytree/xia-zheng-yi-ge-yi-qian-wang-liao-zheng-di-dong-xi)）：

设 $p=\dfrac ab$，则问题转化为 $\left\lceil\dfrac p{c}\right\rceil=\left \lceil\dfrac{\left \lceil p\right\rceil}{c}\right\rceil$。不妨反证。若 $\left\lceil\dfrac p{c}\right\rceil\neq \left \lceil\dfrac{\left \lceil p\right\rceil}{c}\right\rceil$，由于 $p\le \left\lceil p\right\rceil$，则必然存在整数 $n$ 满足 $\dfrac pc\le n\lt \dfrac{\lceil p\rceil}c$，即 $p\le cn\lt \lceil p\rceil$。又 $cn$ 是整数，而显然 $[p,\lceil p\rceil)$ 之间不存在整数，故原命题得证。

综上，每次转移的 $k$ 一定都在 $S$ 中。而 $S$ 的大小为 $\Theta(\sqrt n)$，证明：当 $1\le i\le\sqrt n$ 时，显然 $i$ 仅有 $\sqrt n$ 种取值；当 $\sqrt n\lt i$ 时，有 $\dfrac ni\lt \sqrt n$，同样只有 $\sqrt n$ 种取值，证毕。

此题还有一个神秘之处在于使用 umap 会 TLE 后两个点，pbds 的 gp_hash_table 会 TLE 后三个点，而以效率不如 gp_hash_table 而广为人知的 cc_hash_table 却通过了此题。

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define int long long

using namespace std;
using namespace __gnu_pbds;

const int maxn = 3e2 + 10;
const int maxs = 2e3 + 10;
const int mod = 1e9 + 7;

int n, m, k;
int a[maxn][maxn];
int f[maxn][maxs];
int g[maxn][maxs];
int up[maxs], cnt;
cc_hash_table<int, int> bk;

signed main() {
	cin >> n >> m >> k;
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) {
			cin >> a[i][j];
		}
	}
	int l = 1;
	while (l <= k) {
		int m = (k + l - 1) / l;
		int r = m == 1 ? k : (k - 1) / (m - 1);
		up[++cnt] = m;
		bk[m] = cnt;
		l = r + 1;
	}
	g[1][bk[(k + a[1][1] - 1) / a[1][1]]] = 1;
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) {
			for (int k = 1; k <= cnt; k++) {
				f[j][k] = g[j][k];
				g[j][k] = 0;
			}
		}
		for (int j = 1; j <= m; j++) {
			for (int k = 1; k <= cnt; k++) {
				if (i != n) (g[j][bk[(up[k] + a[i + 1][j] - 1) / a[i + 1][j]]] += f[j][k]) %= mod;
				if (j != m) (f[j + 1][bk[(up[k] + a[i][j + 1] - 1) / a[i][j + 1]]] += f[j][k]) %= mod;
			}
		}
	}
	cout << f[m][bk[1]] << endl;
	return 0;
}

```
