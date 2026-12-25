先用数位 DP 统计所有数都挪到第一位的答案，$f(i,0/1)$ 表示前 $i$ 位，合并到第 $1$ 位，第 $i$ 位是否受限的代价和。

考虑如果合并点从左往右移动，代价会是一个单峰函数，所以可以一位一位的向右挪，则可以定义 $g(i,j,0/1)$ 表示前 $i$ 位，合并点从 $j-1$ 挪到 $j$ 的代价变化量，然后把 $g(n,j,?)$ 为正的从答案中减去。注意对每个 $j$ 都要跑一次数位 DP。

转移（不考虑受限位）：
$$
f(i)+x\times(i-1)\mathop\longrightarrow\limits^{x\in[0..k)} f(i+1)
$$
$$
g(i,j)+(-1)^{[i\ge j]}x\mathop\longrightarrow\limits^{x\in[0..k)} g(i+1,j)
$$
两个数位 DP 可以只写一个记忆化深搜。时间复杂度：$\Theta(K^2\log w)$，其中 $w$ 是 $L,R$ 的值域。

```cpp
#include <cstdio>
#include <cstring>
#define int long long
const int maxn = 50 + 3;
const int maxs = 1e4 + 3;
int l, r, k, a[maxn], f[maxn][maxs];
int dfs(int i, int j, int s, bool op) {
	if (s < 0) return 0;
	if (!i) return s;
	if (!op && ~f[i][s]) return f[i][s];
	int res = 0, num = op ? a[i] : k - 1;
	for (int x = 0; x <= num; x++)
		res += dfs(i - 1, j, s + (j == 1 ? x * (i - 1) : (i < j ? -x : x)), op && x == num);
	if (!op) return f[i][s] = res;
	return res;
}
int solve(int x) {
	int len = 0;
	while (x) {
		a[++len] = x % k;
		x /= k;
	} 
	memset(f, -1, sizeof(f));
	int ans = dfs(len, 1, 0, true);
	for (int i = 2; i <= len; i++) {
		memset(f, -1, sizeof(f));
		ans -= dfs(len, i, 0, true);
	}
	return ans;
}
signed main() {
	scanf("%lld%lld%lld", &l, &r, &k);
	printf("%lld\n", solve(r) - solve(l - 1));
	return 0;
}
```
