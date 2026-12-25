[题面](https://www.luogu.com.cn/problem/P2172)

很套路的题。

一眼丁真，看到网格优先考虑建图。

将每个点向可以走到的点连边，会构成一个有向图。显然，答案就是这个有向图的**最小不相交路径覆盖**。

思路是将每个点拆成两个，一个存入边，一个存出边，那显然这样构造出来的图是一个二分图。

可以证明：**原图最小不相交路径覆盖=原图点数-新图最大匹配**。

二分图的最大匹配用 $\text{Dinic}$ 求出来就行了。

所以答案就是 $sum-\text{Dinic}()$，注意用的是 $sum$ 不是 $nm$，因为要减去不能走的点。

代码：

```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define N 5005
using namespace std;
#define id(x,y) (((x)-1)*m+(y))
int n,m,r,c,s,t,sum;
int dx[4],dy[4];
bool a[55][55];
struct Edge{
	int nxt,to,w;
	Edge(int a=0,int b=0,int c=0)
	:nxt(a),to(b),w(c){}
};
struct Edge e[N*6];
int head[N],cnt(1);
inline void AddEdge(int x,int y,int z){
	e[++cnt]=Edge(head[x],y,z);head[x]=cnt;
	e[++cnt]=Edge(head[y],x,0);head[y]=cnt;
}
int dis[N],now[N];
inline bool bfs(){
	memset(dis,0,sizeof(dis));dis[s]=1;
	queue <int> q;q.push(s);now[s]=head[s];
	while(!q.empty()){
		int u(q.front());q.pop();
		for(int i(head[u]);i;i=e[i].nxt){
			int v(e[i].to);
			if(e[i].w&&!dis[v]){
				dis[v]=dis[u]+1;
				now[v]=head[v];
				q.push(v);
			}
		}
	}
	return dis[t];
}
int dfs(int u,int limit){
	if(u==t) return limit;
	int f(0);
	for(int i(now[u]);i&&limit;now[u]=i=e[i].nxt){
		int v(e[i].to);
		if(e[i].w&&dis[v]==dis[u]+1){
			int x(dfs(v,min(limit,e[i].w)));
			e[i].w-=x;e[i^1].w+=x;limit-=x;f+=x;
		}
	}
	if(!f) dis[u]=0;
	return f;
}
inline int Dinic(){
	int ans(0),res;
	while(bfs())
		while(res=dfs(s,inf))
			ans+=res;
	return ans;
}
int main(){
	scanf("%d%d%d%d",&n,&m,&r,&c);
	s=0;t=(n*m<<1)+1;
	for(int i(1);i<=n;++i)
		for(int j(1);j<=m;++j){
			char ch;scanf(" %c",&ch);
			a[i][j]=(ch=='x');
			sum+=!a[i][j];
		}
	dx[0]=r;dy[0]=c;
	dx[1]=r;dy[1]=-c;
	dx[2]=c;dy[2]=r;
	dx[3]=c;dy[3]=-r;
	for(int i(1);i<=n;++i)
		for(int j(1);j<=m;++j){
			if(a[i][j]) continue;
			int u(id(i,j));
			AddEdge(s,u,1);
			AddEdge(u+n*m,t,1);
			for(int k(0);k<4;++k){
				int _i(i+dx[k]),_j(j+dy[k]);
				if(_i>n||_j<1||_j>m) continue;
				if(a[_i][_j]) continue;
				AddEdge(u,id(_i,_j)+n*m,1);
			}
		}
	printf("%d\n",sum-Dinic());
	return 0;
}
```
