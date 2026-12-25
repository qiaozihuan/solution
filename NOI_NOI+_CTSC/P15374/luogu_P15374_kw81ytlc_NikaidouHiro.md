我咋场切了？

先考虑是一条链怎么做。首先起点不能是叶子，之后你发现起点和终点的具体位置是不重要的，因为只要存在一个方案，我们必然能通过合理分配睡觉，来让整个过程维持在这条链内。

设 $dp_i$ 表示爬升 $i$ 格的最小代价。发现直接考虑睡觉不好求解，不妨直接把睡觉和爬升并为一步，用 $2$ 的代价爬升 $b_i-1$ 格，爬过头后也不妨假设可以透支一些高度，最后再用睡觉补回来。那么有转移：

$$dp_i=\min_j dp_{i-b_{j}+1}+2$$

将这个 dp 做到 $2(n-1)$ 之后再进行睡觉，做这个转移：

$$dp_i\gets dp_{i+1}+1$$

求出了 dp 数组之后，剩下的拆贡献部分是简单的。

再来看树的情况。实际上是给了你树的一组链剖分，滑动就是在对应的链上滑动。我们发现所有叶子的深度相同，也就是 dp 的边界条件是不会改变的！

进一步发掘性质，这个剖分还是一组长链剖分。我们直接将每个子树的贡献归到长链上，合并长链时计算子树内到子树外的贡献即可。这个在算出 dp 值后也是简单的。时间复杂度沿用长剖的分析，总复杂度为 $\mathcal{O}(nm)$。

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<algorithm>
using namespace std;
typedef long long ll;
const int MAXN=2e5+10;
const int MAXM=1e2+10;
vector<int>g[MAXN];ll ans;
int n,m,d[MAXN],b[MAXN],p[MAXN];
inline void init(int u){for(int v:g[u])init(v),d[u]=d[v]+1;}
inline vector<int> dfs(int u){
	vector<int>tmp;
	for(int x=u;~x;tmp.emplace_back(x),x=p[x]);
	int len=tmp.size(),lim=len<<1;
	reverse(tmp.begin(),tmp.end());
	vector<int>dp(lim,1e9),cnt(len,1);dp[0]=0;
	for(int i=1;i<lim;i++){
		for(int j=1;j<=m;j++){
			if(b[j]>=len-1)continue;
			if(b[j]<=i)dp[i]=min(dp[i],dp[i-b[j]]+2);
		}
	}
	for(int i=lim-1;i;i--)dp[i-1]=min(dp[i-1],dp[i]+1);
	for(int i=0;i<len;i++)if(dp[i]>=1e9)dp[i]=0;
	vector<ll>s(len);
	for(int i=1;i<len;i++)s[i]=s[i-1]+dp[i];
	for(int i=0;i<len;i++){
		int x=tmp[i];
		for(int v:g[x]){
			if(v==p[x])continue;
			vector<int>tcnt=dfs(v);
			for(int j=1;j<tcnt.size();j++){
				int c=tcnt[j];cnt[j]+=c;
				ans+=(s[len-j-1]-s[i-j-1])*c;
				if(dp[i-j])ans+=((ll)dp[i-j]*i+(ll)i*(i+1)/2)*c;
			}
		}
	}
	for(int i=1;i<=len;i++)ans+=(ll)i*(i-1)/2;
	for(int i=1;i<len;i++)ans+=(ll)dp[i]*(len-i-1);
	return cnt;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=2,u;i<=n;i++)scanf("%d",&u),g[u].emplace_back(i);
	for(int i=1;i<=n;i++)scanf("%d",&p[i]);init(1);
	for(int i=1;i<=m;i++)scanf("%d",&b[i]),b[i]--;dfs(1);
	printf("%lld",ans);
	return 0;
}
```
