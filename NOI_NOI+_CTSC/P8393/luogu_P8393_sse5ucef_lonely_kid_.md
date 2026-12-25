## [P8393 [BalticOI 2022] Stranded Far From Home (Day2)](https://www.luogu.com.cn/problem/P8393)

根据题目性质可以知道只有当村庄人数不小于相邻村庄的人数才能将两个村庄合并，这启示我们考虑任意一个村庄时需要先将相邻更小的村庄合并再逐步合并更大的村庄。

因此可以想到按人数排序建立 Kruskal 重构树，每个村庄作为一个节点，其人数作为该节点的点权，将权值大的节点向权值小的节点连边，计算每个节点对应的子树的权值和 $cnt$，最后从根节点也就是点权最大的节点跑一遍 dfs 判断每个节点是否可以将所有节点合并即可。

对于一个非根节点 $u$ 能够合并所有节点当且仅当 $cnt_u$ 不小于其父节点 $p_u$ 的权值 $s_{p_u}$ 且 $p_u$ 能够合并所有节点。第一个条件根据题目要求容易证得，第二个条件是因为该节点要合并所有节点必先经过其父节点再继续向上合并，若其父节点无法向上合并那么该节点自然也就无法合并所有节点。

:::success[代码]
```cpp
#include<iostream>
#include<vector>
#include<algorithm>
#define ll long long
using namespace std;
int n,m;
int id[200005];
int s[200005];
int fa[200005];
ll cnt[200005];
int ans[200005];
bool vis[200005];
vector<int> e[200005];
vector<int> edges[200005];
bool cmp(int a,int b){return s[a]<s[b];}
int find(int x)
{
	if(fa[x]!=x)fa[x]=find(fa[x]);
	return fa[x];
}
void dfs(int u)
{
	for(int i=0;i<edges[u].size();i++)
	{
		int v=edges[u][i];
		if(s[u]>cnt[v]||!ans[u])ans[v]=0;
		dfs(v);
	}
}
int main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>s[i];
	for(int i=1;i<=m;i++)
	{
		int a,b;
		cin>>a>>b;
		e[a].push_back(b);
		e[b].push_back(a);
	}
	for(int i=1;i<=n;i++)fa[i]=i,id[i]=i,cnt[i]=s[i];
	sort(id+1,id+1+n,cmp);
	for(int i=1;i<=n;i++)
	{
		int u=id[i];
		vis[u]=1;
		for(int j=0;j<e[u].size();j++)
		{
			int v=e[u][j],f=find(v);
			if(!vis[v]||f==u)continue;
			fa[f]=u;
			cnt[u]+=cnt[f];
			edges[u].push_back(f);
		}
	}
	fill(ans+1,ans+1+n,1);
	dfs(id[n]);
	for(int i=1;i<=n;i++)cout<<ans[i];
	return 0;
}
```

:::
