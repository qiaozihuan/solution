感觉就是方格取数加强版的双倍经验啊。

考虑网络流，一条源汇点间的流表示一辆车的行动路线。

按照方格取数加强版的套路，对于所有非障碍点 $u$，我们将其拆点成 $u_1,u_2$，然后 $u_1\to u_2$ 连容量为 $1$，若 $u$ 中有石头，费用为 $1$，否则为 $0$。

然后再连 $u_1\to u_2$，容量为 $+\infty$，费用为 $0$。

这两条边分别表示第一次走到这个点和之后再走这个点的情况，也就是第一次可以拿到石头，之后无论走多少次都拿不到石头。

然后就是正常 $(x,y)\to(x+1,y)$ 和 $(x,y)\to(x,y+1)$ 的连边了，注意拆了点所以要区分出点和入点。

之后跑最大费用最大流即可。

输出方案的话每次找反图上的汇点到源点的一条路径即可。

代码：

```cpp
#include<bits/stdc++.h>
#define INF 0x3f3f3f3f
#define N 10000
#define M 50000
using namespace std;
int n,k,m,g[50][50],S,T;
struct Edge{
	int nxt,to,flw,cst,dir;
	Edge(int a=0,int b=0,int c=0,int d=0,int e=-1)
	:nxt(a),to(b),flw(c),cst(d),dir(e){}
} e[M];
int head[N],cnt(1);
inline void AddEdge(int x,int y,int f,int c,int d=-1){
	e[++cnt]=Edge(head[x],y,f,c,d);head[x]=cnt;
	e[++cnt]=Edge(head[y],x,0,-c);head[y]=cnt;
}
bool vis[N];
int dis[N],cur[N];
queue <int> q;
inline bool BFS(){
	memset(vis,0,sizeof(vis));
	memset(dis,0x3f,sizeof(dis));
	q.push(S);dis[S]=0;vis[S]=1;
	while(!q.empty()){
		int u(q.front());q.pop();
		cur[u]=head[u];vis[u]=0;
		for(int i(head[u]);i;i=e[i].nxt){
			int v(e[i].to);
			if(e[i].flw&&dis[v]>dis[u]+e[i].cst){
				dis[v]=dis[u]+e[i].cst;
				if(!vis[v]) q.push(v),vis[v]=1;
			}
		}
	}
	return dis[T]^dis[0];
}
int DFS(int u,int limit){
	if(u==T||!limit) return limit;
	vis[u]=1;int f(0);
	for(int i(cur[u]);i&&limit;i=e[i].nxt){
		cur[u]=i;int v(e[i].to);
		if(!vis[v]&&e[i].flw&&dis[v]==dis[u]+e[i].cst){
			int t(DFS(v,min(limit,e[i].flw)));
			limit-=t;f+=t;e[i].flw-=t;e[i^1].flw+=t;
		}
	}
	if(!f) dis[u]=0;
	return vis[u]=0,f;
}
inline void MCMF(){
	while(BFS())
		while(DFS(S,INF));
}
void Find(int u,int now){
	if(u==n*m) return;u+=n*m;
	for(int i(head[u]);i;i=e[i].nxt)
		if((~e[i].dir)&&e[i^1].flw){
			printf("%d %d\n",now,e[i].dir);
			Find(e[i].to,now);--e[i^1].flw;break;
		}
}
int main(){
	scanf("%d%d%d",&k,&m,&n);
	for(int i(1);i<=n;++i)
		for(int j(1);j<=m;++j)
			scanf("%d",&g[i][j]);
	AddEdge(S=(n*m<<1)+1,1,k,0);
	AddEdge(n*m<<1,T=S+1,k,0);
	for(int i(1);i<=n;++i)
		for(int j(1);j<=m;++j)
			if(g[i][j]^1){
				int id((i-1)*m+j);
				AddEdge(id,id+n*m,1,-(g[i][j]==2));
				AddEdge(id,id+n*m,INF,0);
			}
	for(int i(1);i<=n;++i)
		for(int j(1);j<=m;++j){
			int id((i-1)*m+j);
			if(i<n) AddEdge(id+n*m,id+m,INF,0,0);
			if(j<m) AddEdge(id+n*m,id+1,INF,0,1);
		}
	MCMF();
	for(int i(1);i<=k;++i) Find(1,i);
	return 0;
}
```
