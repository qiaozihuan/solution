印象很深，在某校内 OJ 上大力卡常、卡空间，故写一篇题解纪念。    
由图的特性切入，注意到图是平面图，得到一个重要的性质：在去除掉东侧无法到达的点后，对于每一个西侧的点到达的都是连续的一段点。   
性质想通了就比较简单了，先跑一遍缩点，对于西侧每个点跑 DFS，计算可以到达的东侧的点段的最高与最低处，为保证复杂度记忆化即可。   
个人认为细节很多，详见代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
#ifdef ONLINE_JUDGE
char buf[1 << 17] , * p1 = buf , * p2 = buf , obuf[1 << 17] , * O = obuf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<17,stdin),p1==p2)?EOF:*p1++)
#endif
inline int read() {
	int x = 0 , f = 1;char ch = getchar();
	while (!isdigit(ch)) { if (ch == '-') f = -1;ch = getchar(); }
	while (isdigit(ch)) x = x * 10 + (ch ^ 48) , ch = getchar();
	return x * f;
}
int n,m,k,l,x,y,z,idx,scc,dfn[300010],low[300010],scv[300010],sum[300010];
bool vis[300010],flag[300010],vis1[300010];
struct node{int x,y,idx;}a[300010];
vector<int>e[300010],ne[300010];
int mp[300010];
stack<int>s;
bool cmp(node x,node y)
{
	if(x.x==y.x)return x.y>y.y;
	return x.x<y.x;
}
void dfs(int u)
{
	vis[u]=1;
	for(auto i:e[u])if(!vis[i])dfs(i);
}
void dfs1(int u)
{
	if(vis1[u])return;
	vis1[u]=1;
	for(auto i:ne[u])
	{
		dfs1(i);
		low[u]=max(low[u],low[i]);
		dfn[u]=min(dfn[u],dfn[i]);
	}
}
void tarjan(int u)
{
	dfn[u]=low[u]=++idx,s.push(u),flag[u]=1;
	for(auto i:e[u])
	{
		if(!dfn[i])tarjan(i),low[u]=min(low[u],low[i]);
		else if(flag[i])low[u]=min(low[u],dfn[i]);
	}
	int las=0;
	if(low[u]==dfn[u])
	{
		scc++;
		do flag[s.top()]=0,las=s.top(),scv[s.top()]=scc,s.pop();
		while(las!=u);
	}
}
int main()
{
	ios::sync_with_stdio(0);
	n=read(),m=read(),k=read(),l=read();
	for(int i=1;i<=n;i++)a[i].x=read(),a[i].y=read(),a[i].idx=i;
	sort(a+1,a+n+1,cmp);
	for(int i=1;i<=n;i++)mp[a[i].idx]=i;
	for(int i=1;i<=m;i++)
	{
		x=read(),y=read(),z=read();
		e[mp[x]].push_back(mp[y]);
		if(z==2)e[mp[y]].push_back(mp[x]);
	}
	for(int i=1;i<=n;i++)if(a[i].x==0)dfs(i);
	for(int i=1;i<=n;i++)
	{
		sum[i]=sum[i-1];
		if((a[i].x==k)&&vis[i])sum[i]++;
	}
	for(int i=1;i<=n;i++)if(!dfn[i])tarjan(i);
	memset(dfn,0x3f,sizeof dfn),memset(low,0,sizeof low);
	for(int i=1;i<=n;i++)
	{
		if(a[i].x==k&&vis[i])dfn[scv[i]]=min(dfn[scv[i]],i),low[scv[i]]=max(low[scv[i]],i);
		if(a[i].x==0)flag[scv[i]]=1;
	}
	for(int i=1;i<=n;i++)
		for(auto j:e[i])
			if(scv[i]!=scv[j])
				ne[scv[i]].push_back(scv[j]);
	for(int i=1;i<=scc;i++)if(flag[i])dfs1(i);
	for(int i=1;i<=n;i++)
	{
		if(a[i].x)continue;
		if(dfn[scv[i]]==0x3f3f3f3f)cout<<0<<'\n';
		else cout<<sum[low[scv[i]]]-sum[dfn[scv[i]]-1]<<'\n';
	}
	return 0;
}
```
