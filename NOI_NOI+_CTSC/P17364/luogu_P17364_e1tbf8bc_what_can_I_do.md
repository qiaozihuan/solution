[传送门](https://www.luogu.com.cn/problem/P17364)

目前洛谷题解区的三篇题解都还是菜了，写的是 $O(n^4)$ 的做法，其实可以做到 $O(n^3)$。

首先考虑树形 dp，设 $dp_{i,j}$ 表示点 $i$ 在第 $j$ 天收到消息时已 $i$ 为根的子树的愤怒值总和最小是多少。

对于每个点 $i$，dp 转移的话考虑枚举 $j$ 表示点 $i$ 在第 $j$ 天收到消息，记点 $i$ 的儿子个数为 $l$，第 $k$ 个儿子为 $g_{i,k}$，则点 $i$ 的每个儿子收到消息时的天数 $p_k$ 就会和 $j+1,j+2,\dots,j+l$ 一一对应，即 $\{p1,p2,\dots,p_l\}=\{j+1,j+2,\dots,j+l\}$，记序列集合 $P=\{(p1,p2,\dots,p_l)|\{p1,p2,\dots,p_l\}=\{j+1,j+2,\dots,j+l\}\}$，则 $dp_{i,j}=\min_{p\in P}\{\sum_{k=1}^l dp_{g_{i,k},p_k}\}+C_i(D_i-j)^2$。

此时把 $j+1,j+2,\dots,j+l$ 看作 $l$ 个左部点，$p_1,p_2,\dots,p_l$ 看作 $l$ 个右部点，左部点 $u$ 和右部点 $v$ 之间的边权设为 $dp_{g_{i,v},u}$，那么就会发现这题的 dp 实际上是在对这个二分图求最小权完美匹配。然后对于每个 $j$，每次建图跑二分图最小权完美匹配，对于每个点 $i$ 计算 dp 值的复杂度就是 $O(n\times l^3)$ 的，总复杂度为 $O(n^4)$。

不过可以发现，枚举 $j$ 的时候从 $j$ 到 $j+1$，左部点其实只变化了一个点，也就是说 $j+2,j+3,\dots,j+l$ 这些左部点原本的匹配可以保留，只需要把原来左部点 $j+1$ 的匹配取消掉，把左部点 $j+1$ 在图中和右部点的连边改成左部点 $j+l+1$ 和右部点的连边，算一下左部点 $j+l+1$ 的顶标之后跑一下左部点 $j+l+1$ 的匹配就行。这么做对于每个点 $i$ 计算 dp 值的复杂度就变为了 $O(n\times l^2)$，总复杂度降至 $O(n^3)$。

# CODE：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
int n;
ll C[210],D[210];
vector<ll> G[210];
ll dp[210][210];
ll g[210][210];
ll L[210],R[210];
int match[210];
bool visl[210],visr[210];
ll c[210];
int pl[210],pr1[210],pr2[210];
inline bool Dfs(int k,int len)
{
	visl[k]=1;
	for(register int i=1;i<=len;i++)
	{
		if(visr[i]) continue;
		if(L[k]+R[i]==g[k][i])
		{
			visr[i]=1,pr2[i]=k;
			if(!match[i]){match[i]=k;return 1;}
			pl[match[i]]=i;
			if(Dfs(match[i],len)){match[i]=k;return 1;}
		}
		else
		{
			if(L[k]+R[i]-g[k][i]<c[i]) c[i]=L[k]+R[i]-g[k][i],pr1[i]=k;
		}
	}
	return 0;
}
inline void Solve(int x,int len)
{
	for(register int i=1;i<=len;i++) visl[i]=0,visr[i]=0,c[i]=1e12,pl[i]=0,pr1[i]=0,pr2[i]=0;
	while(1)
	{
		int pos=x,p=-1;
		for(register int i=1;i<=len;i++) if(!visr[i]) if(!c[i]){pos=pr1[i],p=i;break;}
		int fl=0;
		if(p!=-1)
		{
			visr[p]=1,pr2[p]=pos;
			if(!match[p]) match[p]=pos,fl=1;
			else
			{
				pl[match[p]]=p;
				if(Dfs(match[p],len)) match[p]=pos,fl=1;
			}
		}
		else fl=Dfs(pos,len);
		if(fl)
		{
			while(pos!=x) pos=pl[pos],match[pos]=pr2[pos],pos=pr2[pos];
			break;
		}
		ll ss=1e12;
		for(register int i=1;i<=len;i++) if(!visr[i]) ss=min(ss,c[i]);
		for(register int i=1;i<=len;i++) if(visl[i]) L[i]-=ss;
		for(register int i=1;i<=len;i++) if(visr[i]) R[i]+=ss;
		for(register int i=1;i<=len;i++) if(!visr[i]) c[i]-=ss;
	}
}
inline void KM(int len)
{
	for(register int i=1;i<=len;i++)
	{
		L[i]=-1e12;
		for(register int j=1;j<=len;j++) L[i]=max(L[i],g[i][j]);
	}
	for(register int i=1;i<=len;i++) R[i]=0;
	for(register int i=1;i<=len;i++) match[i]=0;
	for(register int i=1;i<=len;i++) Solve(i,len);
}
inline ll Get(int len)
{
	ll sum=0;
	for(register int i=1;i<=len;i++) sum+=g[match[i]][i];
	return sum;
}
inline void dfs(int k)
{
	for(register int i=0;i<G[k].size();i++)
	{
		int x=G[k][i];
		dfs(x);
	}
	int len=G[k].size();
	if(len>=1)
	{
		for(register int i=1;i<=len;i++)
			for(register int j=1;j<=len;j++)
				g[i][j]=-dp[G[k][j-1]][i];
		KM(len);
		dp[k][0]=min((ll)(2e9),-Get(len)+C[k]*D[k]*D[k]);
		int fl=0;
		for(register int i=1;i+len<=n;i++)
		{
			if(fl){dp[k][i]=2e9;continue;}
			for(register int j=1;j<=len;j++) if(dp[G[k][j-1]][i+len]==2e9){fl=1;break;}
			if(fl){dp[k][i]=2e9;continue;}
			int pos=(i-1)%len+1;
			for(register int j=1;j<=len;j++) g[pos][j]=-dp[G[k][j-1]][i+len];
			L[pos]=-1e12;
			for(register int j=1;j<=len;j++) L[pos]=max(L[pos],g[pos][j]-R[j]);
			for(register int j=1;j<=len;j++) if(match[j]==pos){match[j]=0;break;}
			Solve(pos,len);
			dp[k][i]=min((ll)(2e9),-Get(len)+C[k]*(D[k]-1ll*i)*(D[k]-1ll*i));
		}
		for(register int i=n-len+1;i<=n;i++) dp[k][i]=2e9;
	}
	else
	{
		for(register int i=0;i<=n;i++) dp[k][i]=C[k]*(D[k]-1ll*i)*(D[k]-1ll*i);
	}
}
int main()
{
	scanf("%d",&n),n++;
	for(register int i=2;i<=n;i++)
	{
		int fa;
		scanf("%lld%lld%d",&C[i],&D[i],&fa),fa++;
		G[fa].push_back(i);
	}
	dfs(1);
	printf("%lld\n",dp[1][0]);
	return 0;
}
```
