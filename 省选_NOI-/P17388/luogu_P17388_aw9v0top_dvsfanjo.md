更新：修改了一处代码中的笔误。

## solution

将矩阵转置后使得 $n\ge m$ 于是每列最多仅有 $20$ 个数，进行状压。

设 $f_{i,S}$ 和 $g_{i,S}$ 为当前行、集合的最大答案、答案的方案数，转移显然有：

$$
f_{i,S}=\max(f_{i-1,T})+|S|
$$

$$
g_{i,S}=\sum_{T}^{f_{i-1,T}=f_{i,S}-|S|}g_{i-1,T}
$$

其中 $T$ 表示和 $S$ 不存在相邻的集合，换句话说 $T$ 是 $S$ 补集的子集，暴力枚举子集 $O(4^m)$，优化枚举子集 $O(3^m)$，使用 SOSDP 达到 $O(m2^m)$。

然后我就学习了一下 SOSDP ，具体的定义 $sta(S,x)$ 为仅与 $S$ 前 $x$ 位不同的 $S$ 的子集的集合，比如：

```
sta(11011, 3) = {11000, 11001, 11010, 11011}
```

此时这个东西就可以按 $x$ 从小到大进行合并了，具体如下：

$$
sta(S,x)=\begin{cases}
 sta(S,x-1) & \text{S 的第 x 位为 0} \\
 sta(S,x-1) \bigcup sta(S\oplus 2^x,x-1) & \text{S 的第 x 位为 1}
\end{cases}
$$

事实上不需要显式维护集合，只需要维护集合中 DP 的最大值和方案数，然后合并就行了，这个 $sta(S,x)$ 的第二维直接滚掉即可。

## code

```cpp
#include <bits/stdc++.h>
#define int long long
#define fi first
#define se second
using namespace std;
const int maxn = 405, maxm = 1 << 20, p = 998244353, inf = 1e18;
int n, m, mp[maxn][maxn], a[maxn], f[2][maxm], g[2][maxm], F[maxm], G[maxm];
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) 
		for (int j = 1; j <= m; j++) {
			char ch; cin >> ch;
			(n > m ? mp[i][j] : mp[j][i]) = ch - '0';
		}
	if (n < m) swap(n, m);
	for (int i = 1; i <= n; i++) 
		for (int j = 1; j <= m; j++) if (mp[i][j] == 2)
			mp[i][j] = mp[i - 1][j] = mp[i][j - 1] = 0, 
			mp[i + 1][j] = mp[i][j + 1] = 0;
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= m; j++)
			a[i] = (a[i] << 1) | mp[i][j];
	for (int s = 1; s < (1 << m); s++) f[0][s] = -inf;
	g[0][0] = 1;
	for (int i = 1; i <= n; i++) {
		int now = i & 1, lst = now ^ 1;
		for (int s = 0; s < (1 << m); s++)
			g[now][s] = 0, f[now][s] = -inf, 
			F[s] = f[lst][s], G[s] = g[lst][s];
		for (int bit = 0; bit < m; bit++)
			for (int s = (1 << m) - 1; s >= 0; s--)
				if (s & (1 << bit)) {
					if (F[s ^ (1 << bit)] > F[s]) 
						F[s] = F[s ^ (1 << bit)], G[s] = G[s ^ (1 << bit)];
					else if (F[s ^ (1 << bit)] == F[s])
						(G[s] += G[s ^ (1 << bit)]) %= p;
				}
		for (int s = 0; s < (1 << m); s++) {
			int t = ((1 << m) - 1) ^ s; 
			if (s & (s << 1) || (s & a[i]) != s || F[t] == -inf) continue;
			f[now][s] = F[t] + __builtin_popcount(s),
			g[now][s] = G[t];
		}
	}
	int maxx = 0, cnt = 0;
	for (int s = 0; s < (1 << m); s++)
		if (maxx < f[n & 1][s]) maxx = f[n & 1][s], cnt = g[n & 1][s];
		else if (maxx == f[n & 1][s]) (cnt += g[n & 1][s]) %= p;
	cout << maxx << ' ' << cnt << '\n'; 
	return 0;
}
```
