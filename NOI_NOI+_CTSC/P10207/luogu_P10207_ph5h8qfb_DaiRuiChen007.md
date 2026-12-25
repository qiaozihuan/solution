[Problem Link](https://www.luogu.com.cn/problem/P10207)

**题目大意**

> 给定 $n$ 个球，位置为 $a_1\sim a_n$，$q$ 次询问 $x,y,t$，要求从 $x$ 走到 $y$，要走到每个球的位置上并拿起所有球，当你拿着 $k$ 个球时移动速度为 $\dfrac 1{k+1}$，求是否能在 $t$ 时间内到达。
>
> 数据范围：$n,q,a_i,x,y,t\le 5\times 10^5$。

**思路分析**

考虑对 $a_i$ 去重，注意到如果有 $m$ 个本质不同的 $a_i$，那么代价至少为 $\dfrac {m(m+1)}2$，因此 $m$ 只有 $\mathcal O(\sqrt t)$ 级别。

注意到一个球所在位置如果被经过多次，肯定是最后一次经过时拿上最优。

因此每条路径第一次拿起的球一定是 $a_1/a_n$，并且任何时候拿的球都是一段后缀和一段前缀。

考虑区间 dp，设 $f_{l,r,0/1,0/1}$ 表示从 $1/n$ 出发，已经拿走了 $a_{1\sim l-1},a_{r+1\sim n}$ 范围内的球，当前在 $l/r$ 的方案数。

转移是容易的，复杂度 $\mathcal O(m^2)=\mathcal O(t)$。

查询时枚举起点并找到最接近终点的节点判断答案即可。

时间复杂度 $\mathcal O(t+q\log n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=1005,MAXL=5e5+5,inf=1e9;
int n,m,q,cnt[MAXL],a[MAXL];
ll dp[MAXN][MAXN][2][2];
signed main() {
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;++i) scanf("%d",&a[i]),++cnt[a[i]];
	scanf("%d",&q);
	for(int i=1;i<=m;++i) cnt[i]+=cnt[i-1];
	sort(a+1,a+n+1),n=unique(a+1,a+n+1)-a-1;
	if(n>=1000) {
		while(q--) puts("No");
		return 0;
	}
	memset(dp,0x3f,sizeof(dp));
	dp[1][n][0][0]=dp[1][n][1][1]=0;
	for(int len=n-1;len;--len) for(int l=1,r=len;r<=n;++l,++r) {
		ll s=cnt[a[l]-1]+cnt[m]-cnt[a[r]]+1;
		for(int x:{0,1}) {
			dp[l][r][x][0]=min(dp[l-1][r][x][0]+s*(a[l]-a[l-1]),dp[l][r+1][x][1]+s*(a[r+1]-a[l]));
			dp[l][r][x][1]=min(dp[l-1][r][x][0]+s*(a[r]-a[l-1]),dp[l][r+1][x][1]+s*(a[r+1]-a[r]));
		}
	}
	for(int s,t,k;q--;) {
		scanf("%d%d%d",&s,&t,&k);
		ll ans=inf;
		if(t<=a[n]) {
			int i=lower_bound(a+1,a+n+1,t)-a;
			ans=min(ans,dp[i][i][0][0]+abs(s-a[1])+1ll*(cnt[m]+1)*abs(a[i]-t));
			ans=min(ans,dp[i][i][1][0]+abs(s-a[n])+1ll*(cnt[m]+1)*abs(a[i]-t));
		}
		if(a[1]<=t) {
			int i=upper_bound(a+1,a+n+1,t)-a-1;
			ans=min(ans,dp[i][i][0][0]+abs(s-a[1])+1ll*(cnt[m]+1)*abs(a[i]-t));
			ans=min(ans,dp[i][i][1][0]+abs(s-a[n])+1ll*(cnt[m]+1)*abs(a[i]-t));
		}
		puts(ans+cnt[m]<=k?"Yes":"No");
	}
	return 0;
}
```
