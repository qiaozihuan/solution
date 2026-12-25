看到网格图，首先想到二分图。

将网格黑白染色，则白点只能和黑点结盟。

假设人类没有其它限制，也就是人类可以和任意两个邻居结盟。

如果我们让白点向相邻的黑点连边，可以发现精灵需要匹配一个黑点，人类需要匹配两个白点……

容易想到二分图最大匹配。

建源汇点 $S,T$，让 $S$ 向白点连边，容量为白点的类型（精灵为 $1$，人类为 $2$……），让黑点向 $T$ 连边，容量同理，同时相邻白点黑点间连容量为 $1$ 的边。

则跑一遍最大流，若能跑到满流则输出方案，否则无解。

现在加上“与人类结盟的两个邻居不能在同时在上下或者左右方向”这个限制（~~人类的 b 事怎么这么多~~）。

观察人类能结盟的四种方式，可以发现必须在上下选一个方向结盟，在左右选一个方向结盟。

那我们可以考虑拆点，将代表人类的点拆成两个，一个代表上下方向，一个代表左右方向。

则只需要让 $S$ 向这两个点连容量为 $1$ 的边，或让这两点向 $T$ 连容量为 $1$ 的边。

这段说起来比较容易但写起来没这么简单。

还有输出方案就是找到连接非源汇点的、满流的边，那么这两个点就是相互结盟的。

点数最大的情况是全图人类，为 $4rc$ 个，边数同理，为 $16rc$ 条。

二分图最大匹配是 $O(N\sqrt{M})$，放到这里就是 $O(rc\sqrt{rc})$，常数略大，但跑起来还是很快的。

```cpp
#include<bits/stdc++.h>
#define INF 0x3f3f3f3f
#define N 9805
#define M 80005
using namespace std;
const int dx[]={1,-1,0,0};
const int dy[]={0,0,1,-1};
int r,c,type[75][75],sum1,sum2;
int tot,id[75][75],nx[N],ny[N];
int s,t;
struct Edge{
	int nxt,to,flw;
	Edge(int a=0,int b=0,int c=0)
	:nxt(a),to(b),flw(c){}
} e[M];
int head[N],cnt(1);
inline void AddEdge(int u,int v,int f){
	e[++cnt]=Edge(head[u],v,f);head[u]=cnt;
	e[++cnt]=Edge(head[v],u,0);head[v]=cnt;
}
inline void Build(int u,int vx,int vy,bool flg){
	if(!type[vx][vy]) return;
	if(type[vx][vy]^2) AddEdge(u,id[vx][vy],1);
	else AddEdge(u,id[vx][vy]+flg,1);
}
int dis[N],vis[N],cur[N];
queue <int> q;
inline bool BFS(){
	for(int i(s);i<=t;++i) dis[i]=INF;
	dis[s]=0;q.push(s);
	while(!q.empty()){
		int u(q.front());q.pop();
		for(int i(head[u]);i;i=e[i].nxt){
			if(!e[i].flw) continue;
			int v(e[i].to);
			if(dis[v]==INF) dis[v]=dis[u]+1,q.push(v);
		}
	}
	return dis[t]<INF;
}
int DFS(int u,int limit){
	if(u==t||!limit) return limit;
	vis[u]=1;int f(0);
	for(int i(cur[u]);i&&limit;i=e[i].nxt){
		cur[u]=i;
		if(!e[i].flw) continue;
		int v(e[i].to);
		if(!vis[v]&&dis[v]==dis[u]+1){
			int tmp(DFS(v,min(limit,e[i].flw)));
			e[i].flw-=tmp;e[i^1].flw+=tmp;
			limit-=tmp;f+=tmp;
		}
	}
	if(f) vis[u]=0;
	return f;
}
inline int Dinic(){
	int ans(0),res;
	while(BFS()){
		for(int i(s);i<=t;++i) vis[i]=0,cur[i]=head[i];
		while((res=DFS(s,INF))>0) ans+=res;
	}
	return ans;
}
bool fr[75][75][3][3];
char ans[215][215];
inline void Solve(int u){
	for(int i(head[u]);i;i=e[i].nxt){
		if(e[i].flw) continue;
		int v(e[i].to),dx(nx[v]-nx[u]),dy(ny[v]-ny[u]);
		fr[nx[u]][ny[u]][1+dx][1+dy]=1;
		fr[nx[v]][ny[v]][1-dx][1-dy]=1;
	}
}
int main(){
	scanf("%d%d",&r,&c);
	for(int i(1);i<=r;++i)
		for(int j(1);j<=c;++j){
			scanf("%d",&type[i][j]);
			id[i][j]=++tot;nx[tot]=i;ny[tot]=j;
			if(type[i][j]==2) nx[++tot]=i,ny[tot]=j;
		}
	s=0;t=tot+1;
	for(int i(1);i<=r;++i){
		tot=i&1;
		for(int j(1);j<=c;++j,tot^=1){
			if(!type[i][j]) continue;
			if(tot&1){
				sum1+=type[i][j];
				if(type[i][j]^2){
					AddEdge(s,id[i][j],type[i][j]);
					for(int k(0);k<4;++k) Build(id[i][j],i+dx[k],j+dy[k],k>1);
				}
				else{
					AddEdge(s,id[i][j],1);
					for(int k(0);k<2;++k) Build(id[i][j],i+dx[k],j+dy[k],0);
					AddEdge(s,id[i][j]+1,1);
					for(int k(2);k<4;++k) Build(id[i][j]+1,i+dx[k],j+dy[k],1);
				}
			}
			else{
				sum2+=type[i][j];
				if(type[i][j]^2) AddEdge(id[i][j],t,type[i][j]);
				else{
					AddEdge(id[i][j],t,1);
					AddEdge(id[i][j]+1,t,1);
				}
			}
		}
	}
	if(sum1^sum2) puts("Impossible!");
	else{
		if(Dinic()^sum1) puts("Impossible!");
		else{
			for(int i(1);i<=r;++i){
				tot=i&1;
				for(int j(1);j<=c;++j,tot^=1)
					if(type[i][j]&&(tot&1)){
						Solve(id[i][j]);
						if(type[i][j]==2) Solve(id[i][j]+1);
					}
			}
			for(int i(1);i<=r;++i)
				for(int j(1);j<=c;++j){
					ans[i*3-2][j*3-2]='.';
					ans[i*3-2][j*3-1]=(fr[i][j][0][1]?'X':'.');
					ans[i*3-2][j*3]='.';
					ans[i*3-1][j*3-2]=(fr[i][j][1][0]?'X':'.');
					ans[i*3-1][j*3-1]=(type[i][j]?'O':'.');
					ans[i*3-1][j*3]=(fr[i][j][1][2]?'X':'.');
					ans[i*3][j*3-2]='.';
					ans[i*3][j*3-1]=(fr[i][j][2][1]?'X':'.');
					ans[i*3][j*3]='.';
				}
			for(int i(1);i<=r*3;++i) printf("%s\n",ans[i]+1);
		}
	}
	return 0;
}
```
