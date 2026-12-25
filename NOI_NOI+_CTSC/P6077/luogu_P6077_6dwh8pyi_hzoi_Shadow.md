[题目传送门](https://www.luogu.com.cn/problem/P6077)

# 前置知识

[最小割](https://oi-wiki.org/graph/flow/min-cut/)

# 解法

如果在能相互看到的士兵间连一条边后合法条件就转化为消灭最少的士兵使得上下边界不连通，考虑最小割。

设 $S$ 表示和 $(0,ys)$ 距离 $\le 100$ 的点组成的集合，$T$ 表示和 $(w,ys)$ 距离 $\le 100$ 的点组成的集合。对于 $u \in S,v \in T$ 的有向边 $(u,v)$ 自然是无法删掉的，其容量为 $\infty$；否则容量为 $1$。

为保证转移的有向性，需要先按照纵坐标排序。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long 
#define ull unsigned long long
#define sort stable_sort 
#define endl '\n'
const int inf=0x3f3f3f3f;
pair<int,int>a[260];
struct MinCut
{
	struct node
	{
		int nxt,to,cap,flow;
	}e[140010];
	int head[260],vis[260],dis[260],cur[260],cnt=1;
	void add(int u,int v,int w)
	{
		cnt++;  e[cnt]=(node){head[u],v,w,0};  head[u]=cnt;
		cnt++;  e[cnt]=(node){head[v],u,0,0};  head[v]=cnt;
	}
	bool bfs(int s,int t)
	{
		memset(vis,0,sizeof(vis));
		queue<int>q;
		dis[s]=1;  cur[s]=head[s];
		q.push(s);  vis[s]=1;
		while(q.empty()==0)
		{
			int x=q.front();  q.pop();
			for(int i=head[x];i!=0;i=e[i].nxt)
			{
				if(vis[e[i].to]==0&&e[i].cap>e[i].flow)
				{
					dis[e[i].to]=dis[x]+1;  cur[e[i].to]=head[e[i].to];
					q.push(e[i].to);  vis[e[i].to]=1;
					if(e[i].to==t)  return true;
				}
			}
		}
		return false;
	}
	int dfs(int x,int t,int flow)
	{
		if(x==t)  return flow;
		int sum=0,tmp;
		for(int i=cur[x];i!=0&&sum<flow;i=e[i].nxt)
		{
			cur[x]=i;
			if(dis[e[i].to]==dis[x]+1&&e[i].cap>e[i].flow)
			{
				tmp=dfs(e[i].to,t,min(e[i].cap-e[i].flow,flow-sum));
				if(tmp==0)  dis[e[i].to]=0;
				sum+=tmp;
				e[i].flow+=tmp;  e[i^1].flow-=tmp;
			}
		}
		return sum;
	}
	int Dinic(int s,int t)
	{
		int flow=0;
		while(bfs(s,t)==true)  flow+=dfs(s,t,inf);
		return flow;
	}
}C;
int main()
{
// #define Isaac
#ifdef Isaac
	freopen("in.in","r",stdin);
	freopen("out.out","w",stdout);
#endif
	int h,w,n,s,t,i,j;
	cin>>h>>w>>n;  s=n+1;  t=n+2;
	for(i=1;i<=n;i++)  cin>>a[i].second>>a[i].first;
	sort(a+1,a+1+n);
	for(i=1;i<=n;i++)
	{
		if(a[i].first<=100)  C.add(s,i,1);
		if(a[i].first>=w-100)  C.add(i,t,1);
		for(j=i+1;j<=n;j++)
			if(1ll*(a[i].second-a[j].second)*(a[i].second-a[j].second)+1ll*(a[i].first-a[j].first)*(a[i].first-a[j].first)<=40000)  C.add(i,j,inf);
	}
	cout<<C.Dinic(s,t)<<endl;
	return 0;
}	
```
