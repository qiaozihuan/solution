Too hard。

先考虑操作次数。考察原序列的差分数组 ${d_i=a_i-a_{i-1}}$，发现区间加法操作等于:

- 单点修改 $d_p$，此时修改的区间是 $[1,p-1]$ 或者 $[p,n]$。
- 选择两个位置 $x<y$ 以及整数 $k$。$d_x \gets d_x-k,d_y \gets d_y+k$，此时修改的区间是 $[x,y)$。

如果只用单点修改，显然需要 $n-1$ 次操作。通过手玩发现如果差分数组存在一个数为 $0$ 或者一段数和为 $0$ 那么可以减少一次操作。考虑图论建模，单点修改变为连边自环，选择两个位置修改变为连结这两个位置，那么一个连通块内部可以任意调整，只需要保证总和不变，而自环可以任意改变值。所以一个连通块合法，当且仅当包含至少一个自环或者 $d$ 总和为 $0$，换句话说，我们钦定一个集合 $S$ 是一个极大连通块，那么他需要的操作次数是 $|S| - [\sum_{i \in S} d_i \neq 0]$。那么可以状压 dp，$f_S$ 表示把 $S$ 集合分割为若干和为 $0$ 的集合，最大分割数量，那么 $\text{Answer} = n - 1 - \max f_S$。转移可以暴力枚举子集，$O(3^n)$。

考虑方案数，发现修改之间独立，所以我们统计无序方案数，最后乘以答案的阶乘。
- 考察一个和为零的极大联通块 $S$ 的方案数，发现就是无根生成树个数，方案数为 $|S|^{|S|-2}$。
- 考察一个和非零的极大连通块 $S$ 的方案数，发现就是无根生成树的基础上选择恰好一个点作为自环，由于自环可以选择区间 $[1,p]$ 或 $[p+1,n]$, 所以方案再乘以 $2$，总方案数为 $2|S|^{|S|-1}$。

然后直接 dp 即可做到 $O(3^n)$。$f$ 的转移 naive，$g$ 的转移我们枚举 lowbit 所在连通块即可做到不重不漏。

```cpp
#include <bits/stdc++.h>
#define uint unsigned int
#define ull unsigned long long
#define LL long long
using namespace std;
const int N = 23;
const ull P = 1e9 + 7;
ull Qpow(ull x, ull k, ull P) {
	ull ret = 1, tmp = (x + P) % P;
	while (k) {
		if (k & 1) ret = ret * tmp % P;
		tmp = tmp * tmp % P; k >>= 1;
	} return ret;
}
int n, m;
LL sum[1 << N], A[N], D[N], pw[N], G[1 << N]; int F[1 << N];

int main() {
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n; m = n - 1;
	for (int i = 1; i <= n; i ++) cin >> A[i];
	for (int i = 0; i < m; i ++) D[i] = A[i + 2] - A[i + 1];
	for (int i = 0; i < (1 << m); i ++) for (int j = 0; j < m; j ++)
		if ((i >> j) & 1) sum[i] += D[j];
	pw[1] = 1; for (int i = 2; i <= m; i ++) pw[i] = Qpow(i, i - 2, P);
	int Ans = n - 1; 
	for (int i = 1; i < (1 << m); i ++) { 
		F[i] = (sum[i] == 0); int s = __builtin_popcount(i);
		for (int j = (i - 1) & i; j; j = (j - 1) & i)
			F[i] = max(F[i], F[j] + F[i ^ j]);
		if (sum[i] == 0 && F[i] == 1) G[i] = pw[s];
		else if (sum[i] != 0 && F[i] == 0) G[i] = pw[s] * s * 2 % P;
		int t = i & -i;
		for (int j = (i - 1) & i; j; j = (j - 1) & i)
			if ((sum[j] == 0) + F[i ^ j] == F[i] && (j & t) == t) {
				int c = __builtin_popcount(j);
				G[i] = (G[i] + G[i ^ j] * (sum[j] == 0 ? pw[c] : pw[c] * c * 2 % P)) % P;
			}
	} Ans = n - 1 - F[(1 << m) - 1]; ull fact = 1;
	for (int i = 1; i <= Ans; i ++) fact = fact * i % P;
	cout << Ans << "\n" << G[(1 << m) - 1] * fact % P << "\n"; 
	return 0;
}
```
