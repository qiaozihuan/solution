# 题目分析
前置知识：最小割。

最小割板子题。

若不允许租用机器，那么这题就变成了[P2762 太空飞行计划问题](https://www.luogu.com.cn/problem/P2762)。建图如下：

- 源点向工作 $i$ 连容量为 $x_i$ 的边。
- 每个工作向它需要的每个机器连容量为 $+\infty$ 的边。
- 机器 $i$ 向汇点连容量为 $y_i$ 的边。

然后答案就是所有 $x_i$ 的和减去上面建的网络的最小割（**注意并不是最小割本身**）。

考虑这样做的本质。一个割其实是删去某些边使得网络不连通。而由于是最小割，工作与机器之间容量为 $+\infty$ 肯定不会被选为割边。那么对于某个工作和其中一个它需要的机器，只能选源点与工作之间的边或机器与汇点之间的边并把这条边割断（不能都不选，否则源点汇点可以依次通过它们而连通）。

选择源点与工作之间的边就相当于这个工作不做了，它能产生的收入也不要了，对应地在答案中被减掉。这样它所需要的机器对应的边就没必要去割断了，也就不会产生买机器的代价（除非其它工作还需要这个机器）。而选择机器与汇点之间的边就相当于买下这个机器，对应地从答案中减去它的费用。这样只要买了某个工作需要的所有机器，通过这个工作已经到达不了汇点，那么源点和这个工作之间的边就没必要割掉，相当于说就可以去完成这个工作了，它产生的收入在答案中得以保留，没有被扣去。这符合题意。

说了这么多，回来看看可以租用机器的情况下要怎么做。这相当于对于某个工作和其中一个它需要的机器，你多了一种选择——既完成（不割去）这个工作，也不买（不割去）这个机器，而是租用这个机器。这让我们想起那条容量为 $+\infty$ 的边——如果把它的容量改为租用这个机器的费用，那么想要断掉源点到汇点的路径，还可以选择割断这条工作与机器之间的边，相当于租用这个机器，对应地从答案中减去租用的费用。这符合题意。

于是，本题的做法也很显然了——建图如下：

- 源点向工作 $i$ 连容量为 $x_i$ 的边。
- 每个工作向它需要的每个机器连容量为租用机器的费用的边。
- 机器 $i$ 向汇点连容量为 $y_i$ 的边。

然后答案就是所有 $x_i$ 的和减去上面建的网络的最小割。

其中源点可以编号为 $0$，汇点编号为 $n + m + 1$，工作 $i$ 编号为 $i$，机器 $i$ 编号为 $n+i$。

最小割可以用 Dinic 算法求得。

时间复杂度为 $O\left((n + m)^2 (n + m + \sum_{i = 1}^n t_i)\right)$。当然，网络流的题分析时间复杂度的意义不大。

# 参考代码
```cpp
#include<iostream>
#include<queue>
using namespace std;
int n,m;
int nxt[(int)3e6+5],head[2405],cnt=1;
struct edge{
	int v,cap,flow;
} es[(int)3e6+5];
int d[2405],cur[2405];
void link(int u,int v,int cap,int flow){
	es[++cnt]=edge{v,cap,flow};
	nxt[cnt]=head[u];
	head[u]=cnt;
}
bool bfs(){
	queue<int> q;
	for(int i=0;i<=n+m+1;i++) d[i]=0;
	q.push(0);
	d[0]=1;
	while(!q.empty()){
		int now=q.front();
		q.pop();
		for(int i=head[now];i;i=nxt[i]){
			if(!d[es[i].v]&&es[i].cap-es[i].flow>0){
				d[es[i].v]=d[now]+1;
				if(es[i].v==n+m+1) return true;
				q.push(es[i].v);
			}
		}
	}
	return false;
}
int dfs(int now,int minn){
	if(now==n+m+1) return minn;
	int flow=0;
	for(int& i=cur[now];i;i=nxt[i]){
		if(d[es[i].v]==d[now]+1){
			int f=dfs(es[i].v,min(minn,es[i].cap-es[i].flow));
			flow+=f;
			minn-=f;
			es[i].flow+=f;
			es[i^1].flow-=f;
			if(!minn) break;
		}
	}
	return flow;
}
int dinic(){
	int flow=0;
	while(bfs()){
		for(int i=0;i<=n+m+1;i++) cur[i]=head[i];
		flow+=dfs(0,1e9);
	}
	return flow;
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	int tot=0;
	int cost,k,id;
	for(int i=1;i<=n;i++){
		cin>>cost>>k;
		link(0,i,cost,0);
		link(i,0,0,0);
		tot+=cost;
		while(k--){
			cin>>id>>cost;
			link(i,n+id,cost,0);
			link(n+id,i,0,0);
		}
	}
	for(int i=1;i<=m;i++){
		cin>>cost;
		link(n+i,n+m+1,cost,0);
		link(n+m+1,n+i,0,0);
	}
	cout<<tot-dinic();
	return 0;
}
```
