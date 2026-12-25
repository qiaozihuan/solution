一个循环格是完美的等价于每个点恰有一个位置指向。

必要性：

- 若一个位置没有指向它的，则从这个位置走开后不能回来。
- 若一个位置有 $>1$ 个指向它的，而这个位置所处的环中上一个元素只能有 $1$ 个，与 $>1$ 个指向它的所矛盾。

充分性：

假设存在一个点 $x$ 走出去后不能再回来，则一定是进入了一个不含 $x$ 的环。

由于环不含 $x$，必存在第一次从环外进入环的点。

考察这个点，它在环内有上一个点指向它，在环外也有点指向它，与每个点恰有一个位置指向矛盾。

---

考虑网络流，流量的意义为指向某个点，费用的意义为操作次数。将所有点 $i$ 拆成两个点 $i,i'$。

源点向 $i$ 连流量为 $1$，费用为 $0$ 的边，意为有一个方向指出去。

$i'$ 向汇点连流量为 $1$，费用为 $0$ 的边，用最大流满流限制每个点流过来的流量恰为 $1$。

$i$ 向 $j'$ 连流量为 $1$，费用为 $0/1$ 的边。其中 $j$ 是点 $i$ 四联通的点，若为初始方向所指则费用为 $0$，其它情况要操作一次，费用为 $1$。

跑最小费用最大流，求出的费用就是答案。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace Network{
	constexpr int N=500;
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
		vis[x]=true;
		int res=0;auto it=cur[x];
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
	int MCMF(int st,int ed){
		S=st,T=ed,maxflow=cost=0;
		while(SPFA()){
			for(int i=1;i<=n;i++)
				cur[i]=s[i].begin();
			dfs(S,INT_MAX);
		}return cost;
	}
};using Network::add;
constexpr int dx[]={-1,1,0,0};
constexpr int dy[]={0,0,-1,1};
constexpr int N=20;char str[N];
int n,m,idx,id1[N][N],id2[N][N];
int main(){
	scanf("%d%d",&n,&m);
	int S=++idx,T=++idx;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			id1[i][j]=++idx,
			id2[i][j]=++idx;
	auto f=[](int x,int y){
		if(x>n) x=1;if(x<1) x=n;
		if(y>m) y=1;if(y<1) y=m;
		return pair<int,int>{x,y};
	};
	for(int i=1;i<=n;i++){
		scanf("%s",str+1);
		for(int j=1,op;j<=m;j++){
			add(S,id1[i][j],1,0);
			add(id2[i][j],T,1,0);
			switch(str[j]){
				case'U':op=0;break;
				case'D':op=1;break;
				case'L':op=2;break;
				case'R':op=3;break;
			}
			for(int k=0;k<4;k++){
				auto [x,y]=f(i+dx[k],j+dy[k]);
				add(id1[i][j],id2[x][y],1,k!=op);
			}
		}
	}printf("%d",Network::MCMF(S,T));
	return 0;
}
```
