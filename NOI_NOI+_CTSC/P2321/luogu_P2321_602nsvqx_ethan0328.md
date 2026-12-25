## 思路

首先要求出包含关系。这个可以直接 dfs 求。当某机器在另一个机器有输出的地方都有输出，则这个机器包含另一个机器。dfs 代码如下。

```cpp
void dfs(int x,int y,int nx,int ny)
{
	if(!a[x].out[nx]&&a[y].out[ny])
	{
		flg=0;
		return;
	}
	if(!flg)
	{
		return;
	}
	if(vis[nx][ny])
	{
		return;
	}
	vis[nx][ny]=1;
	dfs(x,y,a[x].to[nx][0],a[y].to[ny][0]);
	dfs(x,y,a[x].to[nx][1],a[y].to[ny][1]);
}
```
然后把包含的向被包含的连有向边，问题就变成求一条最长链。发现一个强连通分量中一定可以抠出一条链，所以用 tarjan 缩点。然后图就变成了一个 $DAG$，用拓扑排序去更新到每个点的最长链即可。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=60;
struct mch
{
	int to[N][2];
	bool out[N];
};
int n,ans,dp[N];
mch a[N];
bool flg,vis[N][N];
vector<int> e[N],e2[N];
int ind,cnt,dfn[N],low[N],scc[N],dex[N],num[N];
bool inst[N],inq[N];
stack<int> stk;
queue<int> q;
void dfs(int x,int y,int nx,int ny)
{
	if(!a[x].out[nx]&&a[y].out[ny])
	{
		flg=0;
		return;
	}
	if(!flg)
	{
		return;
	}
	if(vis[nx][ny])
	{
		return;
	}
	vis[nx][ny]=1;
	dfs(x,y,a[x].to[nx][0],a[y].to[ny][0]);
	dfs(x,y,a[x].to[nx][1],a[y].to[ny][1]);
}
void tar(int x)
{
	low[x]=dfn[x]=++ind;
	stk.push(x);
	inst[x]=1;
	for(auto y:e[x])
	{
		if(!dfn[y])
		{
			tar(y);
			low[x]=min(low[x],low[y]);
		}else if(inst[y])
		{
			low[x]=min(low[x],dfn[y]);
		}
	}
	if(dfn[x]==low[x])
	{
		cnt++;
		int tmp=0;
		while(tmp!=x)
		{
			tmp=stk.top();
			inst[tmp]=0;
			scc[tmp]=cnt;
			stk.pop();
			num[cnt]++;
		}
	}
}
int main()
{
	int x,y,z;
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>x>>y;
		for(int j=1;j<=y;j++)
		{
			cin>>z;
			z++;
			a[i].out[z]=1;
		}
		for(int j=1;j<=x;j++)
		{
			cin>>a[i].to[j][0]>>a[i].to[j][1];
			a[i].to[j][0]++;
			a[i].to[j][1]++;
		}
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=n;j++)
		{
			if(i==j)
			{
				continue;
			}
			flg=1;
			memset(vis,0,sizeof(vis));
			dfs(i,j,1,1);
			if(flg)
			{
				e[i].push_back(j);
			}
		}
	}
	for(int i=1;i<=n;i++)
	{
		if(!dfn[i])
		{
			tar(i);
		}
	}
	for(int i=1;i<=n;i++)
	{
		for(auto j:e[i])
		{
			if(scc[i]!=scc[j])
			{
				e2[scc[i]].push_back(scc[j]);
				dex[scc[j]]++;
			}
		}
	}
	for(int i=1;i<=cnt;i++)
	{
		if(dex[i]==0)
		{
			q.push(i);
			inq[i]=1;
			dp[i]=num[i];
			ans=max(ans,dp[i]);
		}
	}
	while(!q.empty())
	{
		x=q.front();
		q.pop();
		for(auto i:e2[x])
		{
			if(inq[i])
			{
				continue;
			}
			dex[i]--;
			dp[i]=max(dp[i],dp[x]+num[i]);
			ans=max(ans,dp[i]);
			if(!dex[i])
			{
				q.push(i);
				inq[i]=1;
			}
		}
	}
	cout<<ans;
}
```
