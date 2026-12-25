这道题比较复杂，需要详细的思考和推导。

选 $T$ 是 $S$ 的子集，这非常麻烦，考虑固定排列，对于 $x \in S$，如果它前缀的导出子图联通，那就记了，这和 $T$ 能有啥关系啊，原问题无非就是：对所有排列求边权乘积，并且对满足条件的 $x \in S$ 额外 $\times 2$。

这都是连续段 dp 题了，明牌跟你打，还不会做吗？考察图的连通性，发现连通块一定是连续编号的，这个反证法就解决了。

先来点简单情况吧，$S=\empty$，然后不考虑连通性的限制，我就是求所有排列，图上权值的贡献，咋办？非常好办啊，考察新数 $p_i$ 插入时，任意的位置都可以放，所以他的贡献就有：$\sum_{k=0}^{i-1} a_i^k$，因此 $ans=\sum_p W(p)=\prod_{i=1}^{n}\sum_{k=0}^{i-1} a_i^k$。

这个会了，该设计状态了。设 $dp_i$ 表示只考虑前 $i$ 个位置，且它们形成恰好一个连通块时，所有方案的总贡献。

初始化显然，$dp_1=1$，当然如果说 $1\in S$，还是要 $\times 2$ 的。

考虑转移，如何让第 $i$ 个点加进来之后整体连通？原序列由若干个连续段组成，我们考虑第一个连续段为 $[1,j]$，它的贡献是 $dp_j$。注意到不同段内值域一定递增，所以 $[1,j]$ 值域就是最小的 $j$ 个数，我们如果要求 $i$ 能连到第一块里，当然是让 $p_i$ 的排名 $k\le j(k\ge1)$ 了。注意到产生逆序对个数为 $i-k$ 个，所以所有方案的总逆序对产生的边的贡献为：$\sum_{c=i-j}^{i-1} a_i^c$。拼起来，转移整体就是：$dp_i=\sum_{j=1}^{i-1}dp_j\cdot g_{j+1,i-1} \cdot (\sum_{c=i-j}^{i-1} a_i^c)$。这个 $g_{j+1,i-1}$ 表示中间没有限制的随便填（意思时还是原来的 $[l,r]$ 但是任意排列）的方案数，我们接下来会说它的算法。当然，不要忘记，如果 $i \in S$，那我们有 $dp_i \leftarrow dp_i \times 2$。

考虑 $g_{l,r}$ 如何计算。刻画一个从 $l$ 算到 $r$ 的过程，我们处理到 $k$ 时，前面有 $k-l$ 个数，他们都可能构成逆序对，所以贡献是 $\sum_{t=0}^{k-l} a_k^t$，算到整体我们就有 $g_{l,r}=\prod_{k=l}^{r}\sum_{t=0}^{k-l} a_k^t$。这个暴力算也太笨了，注意到可以有 $g_{l,r-1} \rightarrow g_{l,r}$ 的递推关系的，算一下就好。

最后的答案统计和 dp 转移过程类似，也是考虑前面的第一段，然后后面就随便放了，我们有 $ans=\sum_{i=1}^{n} dp_i \cdot g_{i+1,n}$。

注意清空和时间复杂度，咱就别用快速幂了，能做到 $O(n^2)$ 的。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod = 998244353;
int n , a[5010] , dp[5010] , g[5010][5010] , v[5010][5010];
bool flag[5010];
int fast_mi(int x , int y)
{
	int ans = 1 , qwq = x;
	while(y)
	{
		if(y & 1) ans *= qwq , ans %= mod;
		y >>= 1 , qwq *= qwq , qwq %= mod;
	}
	return ans;
}
void solve()
{
	scanf("%lld" , &n);
	for(int i = 1 ; i <= n ; i ++) scanf("%lld" , &a[i]);
	for(int i = 1 ; i <= n ; i ++)
	{
		int u = 1;
		for(int j = 0 ; j <= i ; j ++) v[i][j] = (v[i][j - 1] + u) % mod , u *= a[i] , u %= mod;
	}
	for(int i = 1 ; i <= n ; i ++) scanf("%1d" , &flag[i]);
	for(int l = 1 ; l <= n ; l ++)
	{
		g[l][l - 1] = 1;
		for(int r = l ; r <= n ; r ++) g[l][r] = g[l][r - 1] * v[r][r - l] % mod;
	}
	g[n + 1][n] = 1;
	dp[1] = (flag[1] ? 2 : 1);
	for(int i = 2 ; i <= n ; i ++)
	{
		for(int j = 1 ; j < i ; j ++) dp[i] += dp[j] * g[j + 1][i - 1] % mod * ((v[i][i - 1] - v[i][i - j - 1] + mod) % mod) % mod , dp[i] %= mod;
		if(flag[i]) dp[i] *= 2 , dp[i] %= mod;
	}
	int ans = 0;
	for(int i = 1 ; i <= n ; i ++) ans += dp[i] * g[i + 1][n] % mod , ans %= mod;
	printf("%lld\n" , ans);
	
	for(int i = 1 ; i <= n ; i ++) dp[i] = 0;
}
signed main()
{
	int T; scanf("%lld" , &T);
	while(T --) solve();
	return 0;
}
```
