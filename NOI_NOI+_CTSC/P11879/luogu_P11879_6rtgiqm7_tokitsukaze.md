### Solution

依赖关系是要掌握**所有**前置知识点，考虑**最大权闭合子图模型**。

基础想法是，把代价用代数形式表示，根据系数和依赖建图。

##### 代数化

设 $x_i \in \{0, 1\}$ 表示是否通过掌握所有前置知识点来掌握知识点 $i$；

设 $y_i \in \{0, 1\}$ 表示是否掌握知识点 $i$。

则有两种情况：

- 通过掌握所有前置知识点来掌握知识点 $i$，则 $x_i=1$，$y_i=1$，代价 $a_i$。
- 不通过掌握所有前置知识点掌握知识点 $i$，则 $x_i=0$，$y_i=1$，代价 $b_i$。

所以总代价为：

$$cost=\sum{(a_ix_i+b_i(y_i-x_i))}$$

整理得：

$$cost=\sum{(a_i-b_i)x_i} + \sum{b_iy_i}$$

##### 建图

将 $x_i$ 和 $y_i$ 视为节点。$x_i$ 的节点编号为 $i$，$y_i$ 的节点编号为 $i+n$。

接下来考虑如何建图。

根据**集合划分模型**：最终被划分到与源点 $S$ 同一集合（S 集）的节点，意味着**选**，值为 $1$；被划分到与汇点 $T$ 同一集合（T 集）的节点，意味着**不选**，值为 $0$。而我们割掉的边，代表违背初始意愿付出的代价。

对于代价方面，我们**贪心地**假设能够白嫖所有负代价（提前把所有负的 $(a_i-b_i)$ 加上，记为 $sum$），如果不选它们，就要付出惩罚；同时尽量不选正代价，如果选了，也要付出惩罚。所以有这些连边：

- 如果 $(a_i-b_i)<0$，我们想让 $x_i=1$ 来得到这个负收益，如果最终 $x_i=0$（划分到 T 集），就要把收益吐出来作为惩罚。因此连边 $S \rightarrow x_i$，流量为 $-(a_i-b_i)$。
- 如果 $(a_i-b_i)>0$，我们想让 $x_i=0$，如果最终强行让 $x_i=1$（划分到 S 集），就要付出相应的代价。因此连边 $x_i \rightarrow T$，流量为 $(a_i-b_i)$。
- 由于 $b_i>0$，我们默认不想付这个代价，即希望 $y_i=0$。如果最终 $y_i=1$（划分到 S 集），就要付出这个代价。因此连边 $y_i \rightarrow T$，流量为 $b_i$。

对于依赖方面，根据**最大权闭合子图模型**：假设两个节点 $x$ 和 $y$，选了 $x$ 就必须选 $y$，流量为 $+\infty$。所以有这些连边：

- 通过前置知识点来掌握知识点 $i$，即如果 $x_i=1$，则 $y_i$ 必须为 $1$。所以连边 $x_i \rightarrow y_i$，流量为 $+\infty$。

- 如果 $x_i=1$，则知识点 $i$ 的所有前置知识点 $j$ 都必须掌握，即 $y_j$=1。所以连边 $x_i \rightarrow y_j$，流量为 $+\infty$。

- 题目要求知识点 $X$ 必须掌握，所以 $y_X=1$，必选。所以连边 $S \rightarrow y_X$，流量为 $+\infty$。

  Tip：连上了这条边意味着 $y_X$ 强制被拉入 S 集，这就导致 $y_X \rightarrow T$ 这条容量为 $b_X$ 的边必然被割掉，代表默认先付出 $b_X$ 的代价。但如果掌握知识点 $X$ 的所有前置知识点会更优，则 $(a_X-b_X)<0$，已经计入 $sum$ 中，这样最后计算答案时能够抵消，变为 $b_X+(a_X-b_X)=a_X$。所以这么做是对的。

##### 求解

最后答案是：所有与源点 $S$ 相连的负代价之和 $sum$（是负数），加上最小割的结果。

这个可以理解成，这道题其实求的是**最小权闭合子图**，所以把流量全部取负跑最大权闭合子图，最后结果再取负回来。

### Code

:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int INF=0x3f3f3f3f;
const ll LLINF=0x3f3f3f3f3f3f3f3fLL;
const int MAX=200+10;
struct Dinic
{
	#define type int
	const type inf=INF;
	static const int N=200+10;
	struct node
	{
		int from,to;
		type cap,flow;
		node(int u,int v,type c,type f):from(u),to(v),cap(c),flow(f){}
	};
	int n,s,t;
	vector<node> edge;
	vector<int> mp[N];
	int vis[N],dist[N],id[N];
	void init(int _n)
	{
		n=_n;
		edge.clear();
		for(int i=0;i<=n;i++)
		{
			mp[i].clear();
			id[i]=dist[i]=vis[i]=0;
		}
	}
	void add_edge(int from,int to,type cap)
	{
		edge.push_back(node(from,to,cap,0));
		edge.push_back(node(to,from,0,0));
		int m=edge.size();
		mp[from].push_back(m-2);
		mp[to].push_back(m-1);
	}
	bool bfs()
	{
		int i,x;
		memset(vis,0,sizeof vis);
		queue<int>q;
		q.push(s);
		dist[s]=0;
		vis[s]=1;
		while(!q.empty())
		{
			x=q.front();
			q.pop();
			for(i=0;i<mp[x].size();i++)
			{
				node &e=edge[mp[x][i]];
				if(!vis[e.to]&&e.cap>e.flow)
				{
					vis[e.to]=1;
					dist[e.to]=dist[x]+1;
					q.push(e.to);
				}
			}
		}
		return vis[t];
	}
	type dfs(int x,type a)
	{
		if(x==t||!a) return a;
		type flow=0,f;
		for(int &i=id[x];i<mp[x].size();i++)
		{
			node &e=edge[mp[x][i]];
			if(dist[x]+1==dist[e.to]&&(f=dfs(e.to,min(a,e.cap-e.flow)))>0)
			{
				e.flow+=f;
				edge[mp[x][i]^1].flow-=f;
				flow+=f;
				a-=f;
				if(!a) break;
			}
		}
		return flow;
	}
	type max_flow(int _s,int _t)
	{
		s=_s;
		t=_t;
		type res=0;
		while(bfs())
		{
			for(int i=0;i<=n;i++) id[i]=0;
			res+=dfs(s,inf);
		}
		return res;
	}
	type min_cut(int s,int t){return max_flow(s,t);}
	#undef type
}dc; 
/*
O(n^2*m)
bipartite graph: O(m*sqrt(n))

dc.init(n);
dc.add_edge(a,b,cap); a,b: 1~n
*/
int a[MAX],b[MAX];
int main()
{
	int n,m,i,s,t,sum,x,y,w;
	scanf("%d%d",&n,&m);
	s=2*n+1;
	t=s+1;
	dc.init(t);
	while(m--)
	{
		scanf("%d%d",&x,&y);
		dc.add_edge(y,x+n,INF);
	}
	for(i=1;i<=n;i++) scanf("%d",&a[i]);
	for(i=1;i<=n;i++) scanf("%d",&b[i]);
	sum=0;
	for(i=1;i<=n;i++)
	{
		dc.add_edge(i,i+n,INF);
		dc.add_edge(i+n,t,b[i]);
		w=a[i]-b[i];
		if(w<0)
		{
			sum+=w;
			dc.add_edge(s,i,-w);
		}
		else dc.add_edge(i,t,w);
	}
	scanf("%d",&x);
	dc.add_edge(s,x+n,INF);
	printf("%d\n",sum+dc.min_cut(s,t));
	return 0;
}
```
:::
