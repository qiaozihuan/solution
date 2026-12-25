>为什么我的测试点里常含 TLE?
>
>因为我对 OI 爱的深沉。

[传送门](https://www.luogu.com.cn/problem/P5666)

引理一：一个节点为重心，当且仅当以这个节点为根时，各个子树大小均小于或等于 $\frac{n}{2}$（$n$ 为奇数）。

引理二：一个节点的重心，一定在这个节点的重链上。

## 思路
根据引理二，显然可以倍增跳重心，同时根据引理一，判断一个节点是否是重心，可以不用判断所有儿子，只需判断其重儿子及除当前节点及其子树外的节点数量是否满足条件即可。注意倍增终点的父亲也可能是重心，需特判。
```
int query(int now,int u)
{
	for(int i=19; i>=0; i--)
	{
		if(f[now][i]&&sz[u]-sz[f[now][i]]<=sz[u]/2)
		{
			now=f[now][i];
		}
	}
	return now;
}//这里没有特判父亲，会在dfs函数里特判
```

但是如下图所示：
![树的重心](https://cdn.luogu.com.cn/upload/image_hosting/us1ggkhw.png)

当我们割掉 $(u,v)$ 这条边时（$u=1,v=2$），$v$ 的子树可以正常跳，但是我们发现，$u$ 的重儿子被调包了啊！

我们注意到被割掉的 $v$ 仅仅是 $u$ 的一个子树，所以我们可以同时记录次重儿子，当重儿子被割掉时，用次重儿子顶替，同时更新倍增数组。但是如果我们每次都完整更新，复杂度显然萎掉。我们注意到其实大多数数据（$u$ 的子树）都是没有变动的，且 $u$ 的所有祖先显然是和这次倍增无关的，所以只需更新 $u$ 的倍增数组即可。
```
void update(int u)
{
	for(int t=1; t<=19; t++)
	{
		f[u][t]=f[f[u][t-1]][t-1];
	}
}
```
最后别忘了还原数据。
## AC Code
```
#include<cstdio>
#include<cmath>
#include<algorithm>
#include<vector>
using namespace std;
int T;
int n;
int all_sz;
long long ans;
int f[300001][20],second_wc[300001],temp_sz[300001],sz[300001],father[300001];
vector<int>g[300001];
void clear()
{
	for(int i=1; i<=n; i++)
	{
		g[i].clear();
		second_wc[i]=0;
		temp_sz[i]=0;
		sz[i]=0;
		father[i]=0;
		for(int t=0; t<=19; t++)
		{
			f[i][t]=0;
		}
	}
}
void init()
{
	for(int t=1; t<=19; t++)
	{
		for(int i=1; i<=n; i++)
		{
			f[i][t]=f[f[i][t-1]][t-1];
		}
	}
}
void update(int u)
{
	for(int t=1; t<=19; t++)
	{
		f[u][t]=f[f[u][t-1]][t-1];
	}
}
int query(int now,int u)
{
	for(int i=19; i>=0; i--)
	{
		if(f[now][i]&&sz[u]-sz[f[now][i]]<=sz[u]/2)
		{
			now=f[now][i];
		}
	}
	return now;
}
bool check(int u,int all)
{
	return max(sz[f[u][0]],all-sz[u])<=all/2;
}
void dfs1(int u,int fa)
{
	temp_sz[u]=1;
	father[u]=fa;
	for(int i=0; i<g[u].size(); i++)
	{
		int v=g[u][i];
		if(v!=fa)
		{
			dfs1(v,u);
			temp_sz[u]+=temp_sz[v];
			if(temp_sz[v]>temp_sz[f[u][0]])
			{
				second_wc[u]=f[u][0];
				f[u][0]=v;
			}
			else if(temp_sz[v]>temp_sz[second_wc[u]])
			{
				second_wc[u]=v;
			}
		}
	}
	sz[u]=temp_sz[u];
}
void dfs2(int u,int fa)
{
	int now;
	int WC=f[u][0];
	for(int i=0; i<g[u].size(); i++)
	{
		int v=g[u][i];
		if(v!=fa)
		{
			if(v==WC)
			{
				f[u][0]=second_wc[u];
			}
			else
			{
				f[u][0]=WC;
			}
			if(sz[fa]>sz[f[u][0]])
			{
				f[u][0]=fa;
			}
			update(u);
			now=u;
			sz[u]=all_sz-temp_sz[v];
			sz[v]=temp_sz[v];
			father[u]=father[v]=0;
			now=query(u,u);
			ans+=check(now,sz[u])*now+check(father[now],sz[u])*father[now];
			now=v;
			now=query(v,v);	
			ans+=check(now,sz[v])*now+check(father[now],sz[v])*father[now];
			father[u]=v;
			dfs2(v,u);
		}
	}
	f[u][0]=WC;
	sz[u]=temp_sz[u];
	father[u]=fa;
	update(u);
}
int main()
{
	scanf("%d",&T);
	while(T--)
	{
		clear();
		scanf("%d",&n);
		for(int i=1; i<=n-1; i++)
		{
			int u,v;
			scanf("%d%d",&u,&v);
			g[u].push_back(v);
			g[v].push_back(u);
		}
		ans=0;
		dfs1(1,0);
		init();
		all_sz=sz[1];
		dfs2(1,0);
		printf("%lld\n",ans);
	}
	return 0;
}
```
