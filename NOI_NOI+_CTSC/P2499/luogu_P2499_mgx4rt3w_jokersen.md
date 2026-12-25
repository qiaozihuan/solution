两个棋子不能重叠的限制实际是无用的，原因如下：

>若 $x$ 被 $y$ 阻隔，由于棋子间没有区别，可以将 $y$ 移动到 $x$ 要去的位置，$x$ 移动到 $y$ 的位置，步数不变。

因此可以给每个起点终点间连权值为最小步数的边，最小步数可以用 BFS 求出，答案即为这张图的最小匹配。

注意到这是二分图，相当于带权二分图最小匹配问题。

可以用费用流解决：

设源点为 $S$，汇点为 $T$。

记流量为 $w$，费用为 $c$ 的边为 $(w,c)$。

对于每条原图上权值为 $w$ 的边，变为 $(1,w)$。

对于每个起点 $x$，连边 $S\to x,(1,0)$。

对于每个终点 $x$，连边 $x\to T,(1,0)$。

最小费用最大流即为答案。

代码写的是 SPFA 多路增广费用流，需要加上当前弧优化才能通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace Network{
	const int N=1005;
	struct edge{int x,w,c,id;};
	bool vis[N];queue<int>q;
	int n,S,T,maxflow,dis[N];
	int cost;vector<edge>s[N];
	vector<edge>::iterator cur[N];
	void add(int u,int v,int w,int c){
		n=max({n,u,v});
		int id1=s[u].size();
		int id2=s[v].size();
		s[u].push_back({v,w,c,id2});
		s[v].push_back({u,0,-c,id1});
	}
	int dfs(int x,int flow){
		if(x==T) return
			maxflow+=flow,
			cost+=dis[T]*flow,flow;
		auto it=cur[x];	
		int res=0;vis[x]=true;
		for(;it!=s[x].end();it++){
			auto &p=*it;
			if(!vis[p.x]&&p.w&&dis[x]+p.c==dis[p.x]){
				int t=dfs(p.x,min(flow-res,p.w));
				p.w-=t,s[p.x][p.id].w+=t,res+=t;
				if(res==flow) break;
			}
		}cur[x]=it;
		return vis[x]=false,res;
	}
	bool SPFA(){
		memset(vis,0,sizeof vis);
		memset(dis,0x3f,sizeof dis);
		q.push(S),dis[S]=0,vis[S]=true;
		while(!q.empty()){
			int x=q.front();q.pop(),vis[x]=false;
			for(auto p:s[x]) if(p.w&&dis[p.x]>dis[x]+p.c){
				dis[p.x]=dis[x]+p.c;
				if(!vis[p.x]) q.push(p.x),vis[p.x]=true;
			}
		}return dis[T]<0x3f3f3f3f;
	}
	pair<int,int>MCMF(int st,int ed){
		S=st,T=ed,maxflow=cost=0;
		while(SPFA()){
			for(int i=1;i<=n;i++)
				cur[i]=s[i].begin();
			dfs(S,INT_MAX);
		}
		return {maxflow,cost};
	}
};using Network::add;
const int N=105;
array<int,8>dx,dy;
int n,m,k,a,b,ed[N][N];
bool vis[N][N],block[N][N];
struct Point{
	int x,y,step;
}c[5*N];queue<Point>q;
void BFS(int x){
	q.push(c[x]);
	memset(vis,0,sizeof vis);
	vis[c[x].x][c[x].y]=true;
	while(!q.empty()){
		auto t=q.front();q.pop();
		if(ed[t.x][t.y]) add(x,ed[t.x][t.y],1,t.step);
		for(int i=0;i<8;i++){
			int tx=t.x+dx[i],ty=t.y+dy[i];
			if(tx>=1&&tx<=n&&ty>=1&&ty<=m&&!vis[tx][ty]&&!block[tx][ty])
				q.push({tx,ty,t.step+1}),vis[tx][ty]=true;
		}
	}
}
int main(){
	scanf("%d%d%d%d%d",&n,&m,&k,&a,&b);
	int S=(k<<1)+1,T=S+1;
	dx={a,a,-a,-a,b,b,-b,-b};
	dy={b,-b,b,-b,a,-a,a,-a};
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++){
			char c=getchar();
			while(c^'.'&&c^'*') c=getchar();
			block[i][j]=c=='*';
		}
	for(int i=1;i<=k;i++) scanf("%d%d",&c[i].x,&c[i].y);
	for(int i=1,x,y;i<=k;i++) scanf("%d%d",&x,&y),add(ed[x][y]=k+i,T,1,0);
	for(int i=1;i<=k;i++) BFS(i),add(S,i,1,0);printf("%d",Network::MCMF(S,T).second);
	return 0;
}
```
