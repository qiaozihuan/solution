可以想到建新图.

我们可以把无向图的边拆开变成有向图，之后将边变成点

1. 建立超级源点，原点连向所有起点为 $1$ 的边化成的点，边权为原图边权。
2. 建立超级汇点，所有终点为 $n$ 的边化成的点连向汇点，边权为原图边权。
3. 将所有边与它在原图中的反边相连，边权为原图边权。
4. 将原图中一个点连的边按边权排序，设排序完之后所有边化成的点为 $w_1,w_2,\dots,w_k$，在原图的边权为 $t_1,t_2,\dots,t_k$，则将 $w_i$ 和 $w_{i-1}$ 连单向边，边权为 $0$，将 $w_{i-1}$ 和 $w_i$ 连单向边，边权为 $t_i-t_{i-1}$。

在超级原点和超级汇点之间跑最短路，输出结果即可。

提示：

1. 如果你 #1#2 WA，不开 long long 见祖宗
2. 如果你有 TLE 也有 AC，且建图正确，关于 SPFA，它死了

Code:

```
/*
Start Coding:2023.8.13 10:13
Finish Debugging:2023.8.13 11:31
Author:FeS2_qwq
*/
#include<bits/stdc++.h>
#define int long long//不 开 long long 见 祖 宗 ( 悲
#define pii pair<int,int>
#define pip pair<int,pii>
#define mp make_pair
#define fi first
#define se second
#define pb push_back
const int N=114514;
using namespace std;
int cnt1=1;
vector<pip> g[N];
int cnt2,head[N*4];
int dis[N*4];
struct edge
{
	int to,nxt,w;
}e[N*25];//理论上最大应该是M*2*2*3=N*24，但开N*9就能过（玄学）
void add(int u,int v,int w)
{
	e[++cnt2]={v,head[u],w};
	head[u]=cnt2;
}
bool cmp(pip a,pip b)
{
	return a.se.fi<b.se.fi;
}
void dij()
{
	memset(dis,0x3f,sizeof(dis));
	dis[0]=0;
	priority_queue<pii,vector<pii>,greater<pii>> q;
	q.push(mp(0,0));
	while(!q.empty())
	{
		int f=q.top().fi,u=q.top().se;
		q.pop();
		if(f!=dis[u])continue;
		for(int i=head[u];i;i=e[i].nxt)
		{
			int v=e[i].to,w=e[i].w;
			if(dis[v]>dis[u]+w)
			{
				dis[v]=dis[u]+w;
				q.push(mp(dis[v],v));
			}
		}
	}
}
signed main()
{
	int n,m;
	cin>>n>>m;
	for(int i=0,a,b,c;i<m;i++)
	{
		cin>>a>>b>>c;
		g[a].pb(mp(b,mp(c,++cnt1)));
		g[b].pb(mp(a,mp(c,++cnt1)));
	}
	for(auto ed:g[1])//建新图部分 注：超级源点为0，超级汇点为1
	{//对应步骤1 
      int id=ed.se.se,w=ed.se.fi;
		add(0,id,w); 
   }
   for(auto ed:g[n])//对应步骤2 注：由于原图是无向图，所以由n出发的边就是连向n的边的反边
	{
		int id=ed.se.se,w=ed.se.fi;
		add(id^1,1,w);//异或1即为求反边 
	}
	for(int i=1;i<=n;i++)//对应步骤3 
	{
		for(auto ed:g[i])
		{
			int id=ed.se.se,w=ed.se.fi;
			add(id,id^1,w);
		}
   }
   for(int i=1;i<=n;i++)//对应步骤4 
	{
		if(g[i].empty())continue;
		sort(g[i].begin(),g[i].end(),cmp);
		for(auto it=g[i].begin()+1;it!=g[i].end();it++)
		{
			int nid=it->se.se,lid=(it-1)->se.se;
			int nw=it->se.fi,lw=(it-1)->se.fi;
			add(nid,lid,0);
			add(lid,nid,nw-lw);
		}
   }//建图完成，跑最短路即可
	dij();
	cout<<dis[1];
	return 0; 
}
```
