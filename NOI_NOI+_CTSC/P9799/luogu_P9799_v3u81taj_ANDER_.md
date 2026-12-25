若不知道析合树的基本概念，前往 [OI-wiki](https://oi-wiki.org/ds/divide-combine/) 了解。

题面提示明显，考虑析合树。因为排列与树构成双射，考虑对析合树刻画性质。

我们发现条件等价于：

- 根节点为析点。
- 根节点恰有 $n$ 个儿子。

容斥，先考虑根节点为合点的情况。我们发现根节点为合点，且儿子排名递增，当且仅当排列存在一个前缀 $[1,k]$，其值域恰为 $[1,k]$。记 $g_i$ 为第一个满足上述条件的 $k = i$ 的全局方案数。有：

$$
g_i = n! - \sum_{j = 1}^{i - 1}g_j(n - j)!
$$

这个式子的含义是：我们再次容斥，枚举上一个满足条件的位置，减去。

儿子排名递减本质相同。

若一个点是析点，根据析合树性质。其儿子排名的排列仍然构成一个非“间隔排列”。提示我们递推。

记 $h_{i,j}$ 表示将 $i$ 个点分到 $j$ 个孩子里的方案数。枚举最后一个儿子放多少个点，有：

$$
h_{i,j} = \sum_{k = 1}^ih_{i - k,j - 1}k!
$$

记 $f_i$ 表示长度为 $i$ 的，非“间隔排列”数量。有：

$$
f_i = n! - 2\sum_{j = 1}^{i - 1}g_j(i - j)! - \sum_{j = 4}^{i - 1}h_{i,j}f_j
$$

分别对应了减掉合点情况和划分子问题。后一个和式从 $j = 4$ 开始，是因为不存在有 $1,2,3$ 个孩子的析点。证明是容易的。

可以 $\Theta(n^3)$ 递推。也有 $\Theta(n\log^2 n)$ 的多项式做法，但本人不会，参见 [NaCly_Fish 的题解](https://www.luogu.com.cn/article/w7ta5uvn)。

::::info[代码]

``` cpp
#include <bits/stdc++.h>

#define MSOD
using namespace std;
using ll = long long;

const int N = 4e2 + 5;

ll M;
int n;

ll f[N], g[N], fac[N], h[N][N];

void add(ll &x, ll y) {
	x += y;
	if(x >= M) x -= M;
	return;
}

void TEST() {
	cin>>n;
	cout<<f[n]<<endl;
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC>>M;
#endif
	fac[0] = 1;
	for(int i = 1 ; i < N ; i ++) fac[i] = fac[i - 1] * i % M;
	n = 400;
	h[0][0] = 1;
	for(int i = 1 ; i <= n ; i ++) {
		for(int j = 1 ; j <= i ; j ++) {
			ll sm = 0;
			for(int k = 1 ; k <= i ; k ++) add(sm, h[i - k][j - 1] * fac[k] % M);
			h[i][j] = sm;
		}
	}
	g[1] = 1;
	for(int i = 2 ; i <= n ; i ++) {
		g[i] = fac[i];
		for(int j = 1 ; j < i ; j ++) add(g[i], M - g[j] * fac[i - j] % M);
	}
	f[1] = 1, f[2] = 2, f[3] = 0;
	for(int i = 4 ; i <= n ; i ++) {
		f[i] = fac[i];
		ll sm = 0;
		for(int j = 1 ; j < i ; j ++) add(sm, M - g[j] * fac[i - j] % M * 2ll % M);
		add(f[i], sm);
		sm = 0;
		for(int j = 4 ; j < i ; j ++) add(sm, M - h[i][j] * f[j] % M);
		add(f[i], sm);
	}
	while(TC --) TEST();
	return 0;
}

```
::::
