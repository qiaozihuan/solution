## 题目大意
有 $n-2$ 个城市划分给 A 和 B 两个国家（$1$ 号城市属于 A 国，$n$ 号城市属于 B 国），有不同的得分，当其中某两个特定的城市划分给同一个国家，有额外得分，求得分的最大值。
## 思路
将所有得分相加，减去最小割就是答案。接下来就要考虑建图。

首先考虑将城市划分给两个国家，先将所有的城市看作 $n$ 个点，与超级源点 $s$ 和超级汇点 $t$ 相连，边权即为分给 A 国和 B 国的得分。  
**注意：$1$ 号城市与 A 国边权为无穷大，与 B 国边权为 $0$，$n$ 号城市与 B 国边权为无穷大，与 A 国边权为 $0$。**

在考虑两个城市属于同一个国家有额外得分的建边时，不能直接将两个城市连边。~~就是这样错了好几次~~。那么要怎样建边呢？我们可以新建两个节点 $e_1$ 和 $e_2$，将两个城市与$e_1$ 和 $e_2$ 连边，边权设为无穷大。从源点向 $e_1$ 连边，边权就是在 A 国额外得分值，从 $e_2$ 向汇点连边，边权就是在 B 国额外得分值。

还要考虑如果这条公路的两端城市在不同国家的情况，这时需要减去一定的得分 $E$。其实很容易考虑到，在建额外得分的边时，边权直接加上 $E$ 就行了。当两条边都被删的时候就相当于减去了得分 $E$。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define INF 2147483647
const int N=1e5+10;
struct Edge{
	int v,w,next;
}edge[N<<4];
int head[N<<3],tot=1;
void add(int u,int v,int w)
{
	tot++;
	edge[tot].v=v; edge[tot].w=w;
	edge[tot].next=head[u];
	head[u]=tot;
}
int n,m,s,t,w,res,ans;
int x,y,a,b,c,cnt;
int dis[N<<3],now[N<<3];
bool bfs()
{
	for(int i=0;i<=cnt;i++) dis[i]=INF;
	queue<int> que;
	que.push(s); dis[s]=0;
	now[s]=head[s];
	while(!que.empty())
	{
		int e=que.front(); que.pop();
		for(int i=head[e];i;i=edge[i].next)
		{
			int v=edge[i].v;
			if(edge[i].w>0&&dis[v]==INF)
			{
				que.push(v);
				dis[v]=dis[e]+1;
				now[v]=head[v];
				if(v==t) return true;
			}
		}
	}
	return false;
}
int dfs(int e,int sum)
{
	if(e==t) return sum;
	int k,res=0;
	for(int i=now[e];i&&sum;i=edge[i].next)
	{
		now[e]=i;
		int v=edge[i].v;
		if(edge[i].w>0&&dis[v]==dis[e]+1)
		{
			k=dfs(v,min(edge[i].w,sum));
			if(k==0) dis[v]=INF;
			edge[i].w-=k;
			edge[i^1].w+=k;
			res+=k;
			sum-=k;
		}
	}
	return res;
}
int main()
{
	scanf("%d%d",&n,&m);
	s=n+1; t=n+2; cnt=n+2;
	add(s,1,INF); add(1,s,0);
	add(n,t,INF); add(t,n,0);
	//处理1号城市和n号城市 
	
	for(int i=2;i<=n-1;i++)
	{
		scanf("%d",&w);
		ans+=w;
		add(s,i,w); add(i,s,0);
	}
	for(int i=2;i<=n-1;i++)
	{
		scanf("%d",&w);
		ans+=w;
		add(i,t,w); add(t,i,0);
	}
	for(int i=1;i<=m;i++)
	{
		scanf("%d%d%d%d%d",&x,&y,&a,&b,&c);
		a+=c; b+=c; res+=c;
		ans+=a+b;
		cnt++;
		add(s,cnt,a); add(cnt,s,a);
		add(cnt,x,INF); add(x,cnt,0);
		add(cnt,y,INF); add(y,cnt,0);
		cnt++;
		add(cnt,t,b); add(t,cnt,0);
		add(x,cnt,INF); add(cnt,x,0);
		add(y,cnt,INF); add(cnt,y,0);
	}
	//建边 
	
	while(bfs()) ans-=dfs(s,INF);
	//dinic 
	printf("%d\n",ans-res);
	return 0;
}
```
