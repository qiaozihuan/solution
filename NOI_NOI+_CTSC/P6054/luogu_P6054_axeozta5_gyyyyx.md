这是一道[切糕](https://www.luogu.com.cn/problem/P3227)模型的题。

我们可以采取**割边**的方式代表一个变量的**选择**。

我们对每个变量 $i$ 建立 $(i,j)\to(i,j+1)$ 的链，其中 $1\leq j\leq t_i$，并让 $(i,j)\to(i,j+1)$ 的容量为 $v_{i,j}$，割掉这条边代表 $x_i=j$。

接着连 $s\to (i,1)$ 以及 $(i,t_i+1)\to t$，容量无限。

那我们如何表示限制呢？

我们如果割了 $(b_i,j)\to(b_i,j+1)$，那么代表 $x_{b_i}=j$，则 $x_{a_i}\geq j+d_i$，也就是我们不能割 $(a_i,1)\to(a_i,2),(a_i,2)\to (a_i,3),\cdots,(a_i,j+d_i-1)\to(a_i,j+d_i)$。

那我们需要考虑的就是割了 $(b_i,j)\to(b_i,j+1)$ 之后，如何在不割 $(a_i,j+d_i)\to(a_i,j+d_i+1),\cdots,(a_i,t_{a_i})\to(a_i,t_{a_i}+1)$ 的情况下，让 $(a_i,1),(a_i,2),\cdots,(a_i,j+d_i)$ 一定可以由源点到达且到达汇点。

注意到 $(b_i,1)\to (b_i,2),\cdots,(b_i,j-1)\to(b_i,j)$ 是没有被割的，考虑连 $(b_i,j)\to(a_i,j+d_i)$，显然这样可以满足要求。

那么我们现在建图就很明了了：

1. $s\to (i,1)$，容量无限。
2. $(i,j)\to(i,j+1)$，容量为 $v_{i,j}$。
3. $(i,t_i+1)\to t$，容量无限。
4. $(b_i,j)\to(a_i,j+d_i)$，容量无限。

之后我们称第四类边为限制边。

建图之后就像这样：
![](https://cdn.luogu.com.cn/upload/image_hosting/jsqee7ue.png)
但是这样的建图会出现一个严重的问题：如何保证一个变量**只会取一个值**？也就是如何保证一条链**只会被割一条边**？

我们先来思考一下为什么会出现一条链上被割两条甚至更多边。

若不存在限制边，那么显然一条链上只可能割一条边，否则都不可能是最优的。

那么根据限制边的实际含义，我们可以猜想：如果一条链上被割两条边说明我们希望 $x_u,x_v,x_w$ 满足 $x_u\geq x_v+a,x_v\geq x_w+b$，但不满足 $x_u\geq x_w+a+b$，那么此时 $x_v$ 便需要两个取值，代表 $x_v$ 的链便可能被割两条边。

但是其实我们的建图方式的非常完备的，$(x_v,i)\to(x_u,i+a)$ 和 $(x_w,i)\to (x_v,i+b)$ 已经可以完全代替 $(x_wi)\to(x_u,i+a+b)$ 了。

那么到底是什么导致了无法完全限制呢？

等等……我们的建图方式真的完备吗？

来看看这张图：
![](https://cdn.luogu.com.cn/upload/image_hosting/8o4hmxci.png)
注意观察图上红色的边，从图上看，这两条边**只受到了来自下方的链的限制**，而它并**没有限制上方的链**。

但是！实际上如果割掉了红边，上方的链也会受到限制导致无解，只不过我们建图时没有表示出来而已。

如果我们这么割（蓝色代表边被割）：
![](https://cdn.luogu.com.cn/upload/image_hosting/qfsza8np.png)
则会在本身无解的问题上产生“增解”！

并且这种问题只会出现在存在 $d_i>0$ 的图中，这也就解释了为什么在原题中不用考虑这个情况，因为原题中不存在 $d_i>0$。

找到了问题的根源，那我们该如何解决呢？

主流的方式是这样的：连 $(i,j)\to(i,j-1)$ 容量无限的边，那么则会产生这样一类的流：

![](https://cdn.luogu.com.cn/upload/image_hosting/pweeevsh.png)

当然我更喜欢这样改善建图：

![](https://cdn.luogu.com.cn/upload/image_hosting/ukamgrly.png)

总之我们现在就能完全确定建图方式了：

1. $s\to (i,1)$，容量无限。
2. $(i,j)\to(i,j+1)$，容量为 $v_{i,j}$。
3. $(i,t_i+1)\to t$，容量无限。
4. $\forall 1\leq j\leq t_{b_i}$，连 $(b_i,j)\to(a_i,\min(j+d_i,t_{a_i}))$，容量无限。

代码：

```cpp
#include<bits/stdc++.h>
#define DB double
#define eps 1e-8
#define INF 1e18
#define N 10000
#define M 500000
using namespace std;
int _,n,m,p,y,S,T,id[85][85];
int c[85];DB es[85][85];
struct Edge{
	int nxt,to;DB flw;
	Edge(int a=0,int b=0,DB c=0)
	:nxt(a),to(b),flw(c){}
} e[M];
int head[N],cnt(1);
inline void AddEdge(int x,int y,DB f){
	e[++cnt]=Edge(head[x],y,f);head[x]=cnt;
	e[++cnt]=Edge(head[y],x,0);head[y]=cnt;
}
int dis[N],cur[N];
queue <int> q;
inline bool BFS(){
	memset(dis,0,sizeof(dis));
	queue <int> q;q.push(S);dis[S]=1;
	while(!q.empty()){
		int u(q.front());q.pop();cur[u]=head[u];
		for(int i(head[u]);i;i=e[i].nxt){
			int v(e[i].to);
			if(e[i].flw>eps&&!dis[v]){
				dis[v]=dis[u]+1;
				q.push(v);
			}
		}
	}
	return dis[T];
}
DB DFS(int u,DB limit){
	if(u==T||limit<eps) return limit;
	DB f(0);
	for(int i(cur[u]);i&&limit>eps;i=e[i].nxt){
		cur[u]=i;int v(e[i].to);
		if(e[i].flw&&dis[v]==dis[u]+1){
			DB t(DFS(v,min(limit,e[i].flw)));
			e[i].flw-=t;e[i^1].flw+=t;limit-=t;f+=t;
		}
	}
	if(f<eps) dis[u]=0;
	return f;
}
inline void Dinic(){
	DB flw(0),tmp;
	while(BFS()){
		while(tmp=DFS(S,INF))
			flw+=tmp;
		if(flw>=INF) return puts("-1"),void();
	}
	printf("%.6lf\n",flw);
}
int main(){
	scanf("%d",&_);
	while(_--){
		memset(head,0,sizeof(head));cnt=1;
		scanf("%d%d%d%d",&n,&m,&p,&y);S=n*(m+1)+1;T=S+1; 
		for(int i(1);i<=p;++i) scanf("%d",&c[i]);
		for(int i(1),idx(0);i<=n;++i)
			for(int j(1);j<=m+1;++j)
				id[i][j]=++idx;
		for(int j(1);j<=m;++j)
			for(int i(1);i<=n;++i){
				DB F(1),f;es[i][j]=0;
				for(int k(1);k<=p;++k){
					scanf("%lf",&f);
					es[i][j]+=(F*=f)*c[k];
				}
			}
		for(int i(1);i<=n;++i){
			AddEdge(S,id[i][1],INF);
			AddEdge(id[i][m+1],T,INF);
			for(int j(1);j<=m;++j)
				AddEdge(id[i][j],id[i][j+1],es[i][j]);
		}
		for(int i(1);i<=y;++i){
			int u,v,w;scanf("%d%d%d",&u,&v,&w);
			for(int j(max(1,1-w));j<=m+1;++j)
				AddEdge(id[v][j],id[u][min(j+w,m+1)],INF);
		}
		Dinic();
	}
	return 0;
}
```
