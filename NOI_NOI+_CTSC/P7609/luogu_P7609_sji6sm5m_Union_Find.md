套了一个博弈论的壳的数数题。

题目可以简化为将 $n$ 个石子放入 $m$ 个筐，要求第 $i$ 个筐不超过 $a_i$ 个石子，且所有筐的石子数量异或和**不为** $0$ 的方案数。

正难则反，改为求异或和**为** $0$ 的方案数，用总量减去。

# 总方案数

这是简单的，考虑容斥原理，钦定集合 $S$ 中的筐都超过了上界的方案数，那么就是下面的式子。

$$\sum_{S} (-1)^{|S|} \binom{n-\sum_{i \in S}(a_i + 1)+m-1}{m-1}$$

组合数不能求阶乘算，但是可以暴力 $O(m)$ 算，这一部分复杂度 $O(2^mm)$。

# 异或和为 $0$

这是重头戏。异或和为 $0$ 考虑到数位 dp，但是现在有 $m$ 个数字，分别有不同的上界，所以我们的状态改为 $f_{i,s}$，表示从高到低考虑到第 $i$ 位，其中集合 $s$ 的筐目前是顶满上界的，其余的筐都没有上界。

现在的问题就是怎么确定总数为 $n$。注意到异或本质上是二进制的**不进位**加法，所以我们可以存一下进位的值，就可以知道**进位**加法的结果了。

设 $f_{i,s,j}$ 表示从高到低考虑到第 $i$ 位，集合 $s$ 的筐顶到上界，并且我们需要第 $i-1$ 位向第 $i$ 位进位 $j$ 次。注意这里的 $j$ 不会超过 $m$。

转移的时候我们枚举哪些筐加 $1$，就可以知道当前位向第 $i+1$ 位进位了几次，即可转移，时间复杂度 $O(4^mm\log n)$。

当然我们也可以枚举 $s$ 的子集，因为对于 $s$ 外的筐我们只关心有几个加 $1$，所以时间复杂度变成 $O(3^mm^2\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define il inline
#define N 15
il int rd(){
	int s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
const int P = 998244353;
il int ksm(int x, int r){
	int ans = 1;
	for (; r; x = 1ll * x * x % P, r >>= 1) if (r & 1) ans = 1ll * ans * x % P;
	return ans;
}
int n, m, a[N], f[65][(1 << 10) + 5][15], pcp[(1 << 10) + 5], ans, c[N][N];
il int C(int n, int m){
	int ans = 1;
	if (n < m || m < 0) return 0;
	for (int i = 1; i <= m; i++) ans = 1ll * (n - i + 1) % P * ans % P;
	for (int i = 1; i <= m; i++) ans = 1ll * ans * ksm(i, P - 2) % P;
	return ans;
}
il void work(int i, int s, int sub){
	int S = 0;
	for (int t = 1; t <= m; t++) if ((s >> (t - 1)) & 1){
		if (!((a[t] >> i) & 1) && ((sub >> (t - 1)) & 1)) return ;
		if (!((a[t] >> i) & 1) || ((sub >> (t - 1)) & 1)) S |= (1 << (t - 1));
	}
	for (int j = 0; j <= m - pcp[sub]; j++) if (!((j + pcp[sub]) & 1)){
		for (int k = 0; k <= m; k++){
			int x = j + k + pcp[sub];
			if ((x & 1) ^ ((n >> i) & 1)) continue;
			f[i][S][k] = (f[i][S][k] + 1ll * f[i + 1][s][x >> 1] * c[m - pcp[s]][j] % P) % P;
		}
	}
}
signed main(){
	n = rd(), m = rd();
	for (int i = 0; i <= m; i++){
		c[i][0] = 1;
		for (int j = 1; j <= i; j++) c[i][j] = (c[i - 1][j - 1] + c[i - 1][j]) % P;
	}
	for (int i = 1; i <= m; i++) a[i] = rd();
	for (int s = 0; s < (1 << m); s++){
		if (s) pcp[s] = pcp[s ^ (s & -s)] + 1;
		int sum = 0;
		for (int i = 1; i <= m; i++) if ((s >> (i - 1)) & 1) sum += a[i] + 1;
		ans = (ans + 1ll * ((pcp[s] & 1) ? P - 1 : 1) * C(n - sum + m - 1, m - 1) % P) % P;
	}
	f[61][(1 << m) - 1][0] = 1;
	for (int i = 60; ~i; i--) for (int s = 0; s < (1 << m); s++){
		for (int sub = s; sub; sub = (sub - 1) & s) work(i, s, sub);
		work(i, s, 0);
	}
	for (int s = 0; s < (1 << m); s++) ans = (ans - f[0][s][0] + P) % P;
	printf ("%d\n", ans);
	return 0;
}

```
