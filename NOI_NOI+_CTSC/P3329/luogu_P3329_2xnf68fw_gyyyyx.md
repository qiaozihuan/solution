笑死我了，没看到两组数据之间要有空行，挂了无数次。

其实就是一个最小割树的板子题。

最小割树就是一棵满足图上任意两点的最小割都等价于树上对应两点的最小割。

而树上的最小割是平凡的。

这里讲一下建树过程，至于最小割树的证明大家可以看[这篇博客](https://www.luogu.com.cn/article/5w729thn)。

我们首先对于图上随机两点 $u,v$ 求最小割，设其容量为 $w$，则在树上连一条 $u,v$ 之间边权为 $w$ 的无向边。

接着我们分别对最小割把图所分成了两部分分别分治下去，直到只剩一个点为止。

注意每次求最小割要在原图上求。

这样我们会求 $n-1$ 次最小割，也就对应了树上的 $n-1$ 条边。

求完最小割之后问题就好办了，由于图上两点的最小割容量等于树上两点间最短路径上的边权最小值，我们可以对每个询问都 $O(n^2)$ 暴力找点对，询问复杂度是 $O(qn^2)$。

代码：

```cpp
#include<bits/stdc++.h>
#define INF 0x3f3f3f3f
#define LL long long
#define N 500
#define M 10000
using namespace std;
mt19937 engine(time(0));
int _,n,m,__,id[N],S,T;
vector <pair <int,LL> > tree[N];
struct Edge{
	int nxt,to,flw,tmp;
	Edge(int a=0,int b=0,int c=0)
	:nxt(a),to(b),flw(c),tmp(c){}
} e[M];
int head[N],cnt;
inline void AddEdge(int x,int y,int f){
	e[++cnt]=Edge(head[x],y,f);head[x]=cnt;
}
int dis[N],cur[N];
queue <int> q;
inline bool BFS(){
	memset(dis,0,sizeof(dis));
	q.push(S);dis[S]=1;
	while(!q.empty()){
		int u(q.front());q.pop();cur[u]=head[u];
		for(int i(head[u]);i;i=e[i].nxt){
			int v(e[i].to);
			if(e[i].flw&&!dis[v]){
				dis[v]=dis[u]+1;
				q.push(v);
			}
		}
	}
	return dis[T];
}
int DFS(int u,int limit){
	if(u==T||!limit) return limit;
	int f(0);
	for(int i(cur[u]);i&&limit;i=e[i].nxt){
		cur[u]=i;int v(e[i].to);
			if(e[i].flw&&dis[v]==dis[u]+1){
			int t(DFS(v,min(limit,e[i].flw)));
			e[i].flw-=t;e[i^1].flw+=t;limit-=t;f+=t;
		}
	}
	if(!f) dis[u]=0;
	return f;
}
inline LL Dinic(){
	LL flw(0),tmp;
	while(BFS())
		while(tmp=DFS(S,INF))
			flw+=tmp;
	return flw;
}
void Build(int l,int r){
	if(r-l<=1) return;
	int mid(l+r>>1);
	S=id[engine()%(mid-l)+l];
	T=id[engine()%(r-mid)+mid];//随便选两点
	for(int i(2);i<=cnt;++i) e[i].flw=e[i].tmp;//恢复成原图
	LL w(Dinic());//求最小割
	tree[S].push_back(make_pair(T,w));
	tree[T].push_back(make_pair(S,w));//连边
	for(int i(mid=l);i<r;++i)
		if(dis[id[i]]) swap(id[mid++],id[i]);//分成两个集合[l,mid)[mid,r)
	Build(l,mid);Build(mid,r);
}
int Get(int u,int f,int x,bool flg){
	int ret(flg);
	for(auto t:tree[u]){
		int v(t.first),w(t.second);
		if(v^f) ret+=Get(v,u,x,flg|(w<=x));
	}
	return ret;
}
inline int Query(int x){
	int ret(0);
	for(int i(1);i<=n;++i) ret+=Get(i,0,x,0);
	return ret>>1;
}
int main(){
	scanf("%d",&_);
	while(_--){
		scanf("%d%d",&n,&m);
		fill(head+1,head+1+n,0);cnt=1;
		for(int i(1);i<=m;++i){
			int u,v,w;scanf("%d%d%d",&u,&v,&w);
			AddEdge(u,v,w);AddEdge(v,u,w);
		}
		for(int i(1);i<=n;++i) id[i]=i,tree[i].clear();
		Build(1,n+1);//建[1,n)上的树
		scanf("%d",&__);
		while(__--){
			int x;scanf("%d",&x);
			printf("%d\n",Query(x));
		}
		puts("");
	}
	return 0;
}
```
