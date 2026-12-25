# LGP3757 [CQOI2017] 老C的键盘
原题链接：[[CQOI2017] 老C的键盘](https://www.luogu.com.cn/problem/P3757)
## 题目描述
给你一颗二叉树，其中，每个点 $v$ 的父亲编号满足 $\left\lfloor\frac{v}{2}\right\rfloor$，给定 $n-1$ 对关系，表示 $v$ 点的值与父亲的大小关系。问有多少排列满足给出的所有关系。
## 分析

直接枚举所有排列是 $O(n!)$ 的，显然不行；而想用一维状态描述全局又做不到。突破口在于：这些关系只约束 **相对大小**，与具体数值无关。

于是只考虑一棵子树：把子树 $u$ 内的值按相对大小重新编号为 $1\sim sz_u$，则子树内每条关系的真假只依赖这套相对名次。这样每棵子树都能独立计数，最后自底向上合并即可。

设 $dp_{u,i}$（$1\le i\le sz_u$）表示只考虑子树 $u$，满足子树内所有关系，且 $u$ 在子树内排第 $i$ 小的方案数。初始 $sz_u=1$，$dp_{u,1}=1$。

合并时把儿子 $v$ 的子树整体并入父亲当前已合并的集合 $A$，记 $s_1=sz_u$，$s_2=sz_v$。设父亲在 $A$ 中排第 $i$ 小，$v$ 在其子树内排第 $k$ 小，合并后父亲排第 $j$ 小，则 $v$ 的子树中有 $q=j-i$ 个值比父亲小。

组合数的来源：父亲下方共 $j-1$ 个位置，其中 $i-1$ 个来自 $A$、$j-i$ 个来自 $v$ 的子树，交错方式有 $\binom{j-1}{i-1}$ 种；上方同理有 $\binom{s_1+s_2-j}{s_1-i}$ 种。

关系的体现：$v$ 是子树内第 $k$ 小，故 $v$ 的值比父亲大当且仅当 $k>q$，即 $k\ge j-i+1$；反之当且仅当 $k\le j-i$。

于是对 $i\le j\le i+s_2$：

- 若 $p_v>p_u$，
$$dp'_{u,j}=\sum\limits_{i=1}^{s_1}dp_{u,i}\binom{j-1}{i-1}\binom{s_1+s_2-j}{s_1-i}\sum\limits_{k=j-i+1}^{s_2}dp_{v,k}$$

- 若 $p_v<p_u$，
$$dp'_{u,j}=\sum\limits_{i=1}^{s_1}dp_{u,i}\binom{j-1}{i-1}\binom{s_1+s_2-j}{s_1-i}\sum\limits_{k=1}^{\min(s_2,\ j-i)}dp_{v,k}$$

第二式中上界小于 $1$ 时按空和处理。注意等号左边是合并后的新数组，须用临时数组暂存后整体覆盖 $dp_u$，不能原地累加。对 $k$ 的求和用前缀和做到 $O(1)$。

因为父亲编号严格小于儿子编号，按 $i=n,n-1,\dots,2$ 倒序把 $i$ 并到 $\lfloor i/2\rfloor$ 上，就能保证合并时儿子的子树已经算完。

答案即为 $\sum\limits_{i=1}^{n}dp_{1,i}$。单次合并 $O(s_1s_2)$，总时间 $O(n^2)$，空间 $O(n^2)$；组合数用阶乘与逆元预处理，全程对 $10^9+7$ 取模。

## 正解
```cpp
#include <bits/stdc++.h>
#define int long long
#define mod 1000000007
using namespace std;
const int N = 105;
int n;
string s;
int sz[N], dp[N][N], f[N];
int sum[N];
int fac[N], inv[N];
int qpow(int a, int b){
	int res = 1;
	while (b){
		if (b & 1)
			res = res * a % mod;
		a = a * a % mod;
		b >>= 1;
	}
	return res;
}
int C(int n, int m){
	if (n < 0 || m < 0 || n < m)
		return 0;
	return fac[n] * inv[n - m] % mod * inv[m] % mod;
}
void dfs(int fa, int u, int tid){
	sum[0] = 0;
	for (int i = 1; i <= sz[u]; i++){
		sum[i] = (sum[i - 1] + dp[u][i]) % mod;
	}
	memset(f, 0, sizeof(f));
	for (int i = 1; i <= sz[fa]; i++){
		if (!dp[fa][i])
			continue;
		int lim = min(sz[u] + sz[fa], i + sz[u]);
		for (int j = i; j <= lim; j++){
			int tmp = 0;
			if (tid == 0){
				int l = j - i + 1;
				if (l <= sz[u])
					tmp = (sum[sz[u]] - sum[l - 1] + mod) % mod;
			}
			else{
				int r = min(sz[u], j - i);
				if (r >= 1)
					tmp = sum[r];
			}
			if (tmp){
				f[j] = (f[j] + dp[fa][i] * tmp % mod * C(j - 1, i - 1) % mod * C(sz[u] + sz[fa] - j, sz[fa] - i) % mod) % mod;
			}
		}
	}
	for (int i = 1; i <= sz[u] + sz[fa]; i++){
		dp[fa][i] = f[i];
	}
	sz[fa] = sz[u] + sz[fa];
} 
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	cin >> s;
	s = "  " + s;
	fac[0] = 1;
	for (int i = 1; i < N; i++){
		fac[i] = fac[i - 1] * i % mod;
	} 
	inv[N - 1] = qpow(fac[N - 1], mod - 2);
	for (int i = N - 2; i >= 0; i--){
		inv[i] = inv[i + 1] * (i + 1) % mod;
	}
	for (int i = 1; i <= n; i++){
		sz[i] = 1;
		dp[i][1] = 1;
	}
	for (int i = n; i >= 2; i--){
		int fa = i >> 1;
		if (s[i] == '>')
			dfs(fa, i, 1);
		else
			dfs(fa, i, 0);
	}
	int ans = 0;
	for (int i = 1; i <= sz[1]; i++){
		ans = (ans + dp[1][i]) % mod;
	}
	cout << ans;
}
```

> 关于 AI 的使用：本题解使用了 deepseek-flash 对于错别字、一些 DP 转移方程进行了优化。需要注意的是，本题解的思路由作者本人启发。
