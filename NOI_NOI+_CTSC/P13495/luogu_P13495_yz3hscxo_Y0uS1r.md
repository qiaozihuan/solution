## 题意
对 $n\times m$ 的方格填入 $0,1$，其中给定了 $k$ 个位置以及上面的数，求使得每行每列的和均为奇数的方案数。$n,m\leq 2\times 10^5,k\leq 10^6$。
## 分析
先从每个格子的行向列连边，这样得到了一个二分图。

挖掉这 $k$ 个给定的格子，同时使格子对应的行和列点权异或 $1$。问题转化为，在边上填 $0,1$，使得每个点所有边异或和等于自己的点权。

把这个二分图拆成若干个互不影响的连通块。对于一个连通块，设其大小为 $sz$，所含的边数量为 $x$。找出这个连通块的一个生成树，对于生成树外的边随便填数。对于这个生成树的叶子节点，其唯一的一条向上的边权必然固定（因为它在原图中所有其它边都填完了）；同理，填完叶子的边，倒数第二层的边也就固定了。因此自下而上填数，可得这个生成树上的边是固定的。因此，这个连通块的填数方案数为 $2^{x-sz+1}$。那么整个图的方案数即为 $2^{nm-k-n-m+cnt}$，其中 $cnt$ 为连通块个数。

由于我们只关注连通性，所以难点就在如何建边。对于行 $i$，可以发现它被一些限制划分成了若干连续段 $[l_i,r_i]$，则 $i$ 要向 $[l_i,r_i]$ 内每个点连边。考虑转化成 $i\rightarrow l_i,l_i\rightarrow l_i+1,l_i+1\rightarrow l_i+2\cdots, r_i-1\rightarrow r_i$。那么就对于 $[l_i,r_i-1]$ 都要向下一个连边，直接差分，最后所有行都做完了扫一遍看看是否需要连边即可。时间复杂度 $\mathcal O((n+m+k)\alpha(n+m))$。

注意特判无解，这时候一个连通块内由于一条边只会令两端异或 $1$，总异或和不变，则无解的充要条件即为 $\bigoplus_{u\in S} w_u=1$。

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 4e5 + 5, p = 998244353; typedef long long ll;
int n, m, k, f[N], d[N]; bool a[N], b[N]; vector <int> lim[N];
int Find(int x) { return f[x] == x ? x : (f[x] = Find(f[x])); }
ll qpow(ll a, ll b) { ll ret = 1; for(; b; b >>= 1, a = a * a % p) if(b&1) ret = ret * a % p; return ret; }
void Merge(int u, int v) { u = Find(u); v = Find(v); f[u] = v; }
int main() {
	scanf("%d%d%d", &n, &m, &k);
	for(int i = 1; i <= n + m; i++) f[i] = i, a[i] = 1;
	for(int i = 1; i <= k; i++) {
		int x, y, z; scanf("%d%d%d", &x, &y, &z);
		a[x] ^= z, a[y+n] ^= z, lim[x].push_back(y);
	}
	for(int i = 1; i <= n; i++) {
		lim[i].push_back(m + 1); sort(lim[i].begin(), lim[i].end());
		int x = 0; for(auto j : lim[i]) { if(x < j - 1) Merge(i, x + n + 1), d[x+1]++, d[j-1]--; x = j; }
	}
	for(int i = 1; i < m; i++) { d[i] += d[i-1]; if(d[i]) Merge(i + n, i + n + 1); }
	for(int i = 1; i <= n + m; i++) b[Find(i)] ^= a[i];
	int cnt = 0;
	for(int i = 1; i <= n + m; i++) if(Find(i) == i) { cnt++; if(b[i]) return printf("0\n"), 0; }
	printf("%lld\n", qpow(2, max(n * 1ll * m - n - m - k + cnt, 0ll)));
	return 0;
}
```
