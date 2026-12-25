[题目传送门](https://www.luogu.com.cn/problem/P6074)
## 思路
先用[分数规划](https://oi-wiki.org/misc/frac-programming/)。二分答案 $mid$ 考虑关系式：
$$
\frac{\displaystyle\sum a_i}{\displaystyle\sum b_i}\le mid\\
\displaystyle\sum a_i\le mid \times \displaystyle\sum b_i\\
\displaystyle\sum a_i- mid \times \displaystyle\sum b_i\le0\\
\displaystyle\sum (a_i-mid\times b_i)\le 0
$$
于是考虑转换点权。令新点权 $w_i=a_i-mid\times b_i$，则题目转换成所有长为 $m$ 的简单路径上的点权 $w_i$ 之和的最小值 $\min$。

考虑 dp，定义 $dp_{i,j}$ 表示以 $i$ 开头的深度为 $j$ 的所有链的最小值 $\min$。

转移容易，$dp_{u,i}=w_u+\min\{dp_{v,i-1}\}$。其中 $v\in son_u$ 即 $(u,v)\in$ 原图 $G$，$i\ge 1$。

初始化即为 $dp_{u,0}=w_u$，表示单个节点 $u$ 的贡献。

答案呢？我们发现链很容易分成两类：
- 自上而下一条龙。
- 一个父节点分两叉一条龙。

形象吧。于是优化转移。长链剖分。

发现 $dp_{u,i}$ 转移仅从 $dp_{v,i-1}$，第二维固定。$w_i$ 提出来就行。

容易看出这是经典的长链剖分优化 dp，然后做完了。代码看细节。

复杂度带一个 $\log n$，应该是 $O(n\log n)$ 级的。常数不大，优势明显，无需卡常。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+5;
const int inf=1e18;
const double eps=1e-6;
int n,m,a[N],b[N],son[N],sz[N],f[N],res;
double w[N],dp[N],now,s[N];
vector <int> g[N];
void dfs1(int u,int fa){
	for(auto v:g[u]){
		if(v==fa) continue;
		dfs1(v,u);
		if(sz[v]>sz[son[u]]) son[u]=v;
	}
	sz[u]=sz[son[u]]+1;
}
void dfs2(int u,int fa){
	if(son[u]) f[son[u]]=f[u]+1,dfs2(son[u],u); 
	s[u]=s[son[u]];
	for(auto v:g[u]){
		if(v==fa||v==son[u]) continue;
		f[v]=res,res+=sz[v];
		dfs2(v,u);
		for(int i=max(0ll,m-sz[u]);i<min(m,sz[v]);i++) now=min(now,dp[f[v]+i]+s[v]+s[u]+dp[f[u]+m-i-1]+w[u]);
		for(int i=0;i<sz[v];i++) dp[f[u]+i+1]=min(dp[f[u]+i+1],dp[f[v]+i]+s[v]-s[u]);
	}
	s[u]+=w[u],dp[f[u]]=-s[son[u]];
	if(sz[u]>m) now=min(now,dp[f[u]+m]+s[u]);
}
bool check(double x){
	for(int i=1;i<=n;i++) w[i]=a[i]-x*b[i],dp[i]=inf,s[i]=0;
	now=inf,f[1]=1,res=sz[1]+1; 
	dfs2(1,0);
	return now<=0;
}
signed main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=n;i++) scanf("%lld",a+i);
	for(int i=1;i<=n;i++) scanf("%lld",b+i);
	for(int i=1,u,v;i<n;i++){
		scanf("%lld%lld",&u,&v);
		g[u].push_back(v);
		g[v].push_back(u);
	}
	dfs1(1,0);
	double l=0,r=2000,ans=-1;
	while(r-l>eps){
		double mid=(l+r)/2;
		if(check(mid)) ans=mid,r=mid-eps;
		else l=mid+eps;
	}
	if(ans<0) printf("-1");
	else printf("%.2lf",ans);
    return 0;
}
```
撒花！
