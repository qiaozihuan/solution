[原 P](https://www.luogu.com.cn/problem/P2505)

## 简化题意：

对于每一条边，求出它被任意两点的最短路经过的次数。

## 简述思路：

直观的，我们必须要求出任意两点之间的最短路，同时记录它经过的次数。

这个操作洛谷上有原题 [P1144](https://www.luogu.com.cn/problem/P1144)。

我们不难发现，有一些边在最短路中没有贡献，一条边只有在 $ dis_{u}+w=dis_{v} $ 的时候，在对答案做出贡献。

既然这些边没有贡献，我们不妨把它们删除掉。

举个例子，我们构建一个有向图如下。

![](https://cdn.luogu.com.cn/upload/image_hosting/di9p9n02.png)

假设 $ 1 $ 号节点为起点，我们可以把那些没有用的边去掉，可以得到下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/9vojt7sq.png)

显然，只保留最短路径的图构成了一个 DAG。

这是必然的，因为最短路满足如下的两条性质：

1. 最短路中的每一条边都是一条最短路

证明：如果最短路 $ 1 $ 中有一条边不是最短路，那么就一定存在一条最短路$ 2 $，可以使最短路 $ 1 $ 更短，故每一条边都是一条最短路。

2. 最短路中不包含环路

证明：如果最短路中包含环路，因为题目已经指出边权都是正整数，所以不走环路一定比走环路更短，故最短路中不包含环路。

想到 DAG，这道题的思路就已经呼之欲出了。

我们在最短路中，已经正向跑出了每个点到起点的最短路径数量 $ cnt1 $。现在我们可以对着这个 DAG，再反向跑出每个点到终点的最短路径数量 $ cnt2 $，并更新答案即可。

## CODE：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=1e6+10;
const int INF=0x3f3f3f3f;
const int MOD=1e9+7;
long long ans[MAXN];
int n,m,s,t; 
struct node{
	int id;
	int dist;
	node(){	id=0;dist=0;}
	node(int c,int d){id=c;dist=d;}
	bool operator < (const node &x)const{return x.dist<dist;}
};
priority_queue<node> que;
struct linkstar{
	int to,from;
	int w,id;
	int next;
}edge[2*MAXN];
int head[MAXN];
long long cnt1[MAXN],cnt2[MAXN];
int dis[MAXN];
int vis[MAXN];
int escnt;
void add(int from,int to,int w,int id)
{
	edge[++escnt].from=from;
	edge[escnt].to=to;
	edge[escnt].w=w;
	edge[escnt].id=id;
	edge[escnt].next=head[from];
	head[from]=escnt;
}
vector<int> point;
void Dijkstra(int u)//正常的dijkstra+堆优化
{
	for (int i=1;i<=n;i++){
		dis[i]=INF;
		vis[i]=0;
	}
	dis[u]=0;
	cnt1[u]=1;
	que.push(node(u,0));
	while(que.size()){
		node cp=que.top();
		que.pop();
		if(vis[cp.id]) continue;
		vis[cp.id]=true;
		point.push_back(cp.id);
		for (int i=head[cp.id];i!=-1;i=edge[i].next){
			if(dis[edge[i].to]>dis[cp.id]+edge[i].w){
				dis[edge[i].to]=dis[cp.id]+edge[i].w;
				cnt1[edge[i].to]=cnt1[cp.id];
				que.push(node(edge[i].to,dis[edge[i].to]));
			}
			else if(dis[edge[i].to]==dis[cp.id]+edge[i].w){
				cnt1[edge[i].to]=(cnt1[edge[i].to]+cnt1[cp.id])%MOD;
			}
		}
	}
	
}
void toposort()//对DAG进行更新
{
	for (int i=point.size()-1;i>=0;i--){//反向跑图
		int u=point[i];
		cnt2[u]=1;
		for (int j=head[u];j!=-1;j=edge[j].next){
			int v=edge[j].to;
			int id=edge[j].id;
			if(dis[u]+edge[j].w==dis[v]){//寻找最短路径
				cnt2[u]=(cnt2[u]+cnt2[v])%MOD;
				ans[id]=(ans[id]+1ll*cnt1[u]*cnt2[v]%MOD)%MOD;//更新答案
			}
		}
	}
}
int main()
{
	memset(head,-1,sizeof(head));
	int x,y,w;
	cin>>n>>m;
	for (int i=1;i<=m;i++){
		cin>>x>>y>>w;
		add(x,y,w,i);
	}
	for (int i=1;i<=n;i++){
		Dijkstra(i);
		toposort();
		point.clear();
	}
	for (int i=1;i<=m;i++){
		cout<<ans[i]<<endl;
	}
	return 0;
}
```
