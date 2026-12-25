注意到题目数据范围比较特殊，考虑网络流最小割。

考虑如何建图。

首先考虑拆点，把每个点拆成入点和出点，把该点管辖的所有入边连到入点，出边连到出点。

随后入点和出点连接一条容量为 $1$ 的边。这条边能被割掉。

然后再新建一个点来连接不是这个点管辖的边，把出点与这个点连接、这个点与入点连接，这两条边都不能割。

然后跑一遍 `Dinic` 即可。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e4*3,M=5e4*4;
struct Dinic{
	struct edge{
		int v,c,f,nxt;
	}e[M<<1];
	int cnt,n,m,s,t,head[N],now[N],c,p[N],ans,dep[N];
	bool vis[N];
	queue<int>q;
	inline void add(int u,int v,int c,int f){
		e[++cnt]={v,c,f,head[u]},head[u]=cnt;
	}
	inline void add2(int u,int v,int c){add(u,v,c,0),add(v,u,0,0);}
	inline void bfs(){
		memset(vis,0,sizeof vis),memset(dep,0,sizeof dep);
		q.push(s),vis[s]=1;
		for(int i=1;i<=c+c+n;++i)now[i]=head[i];
		while(q.size()){
			int u=q.front();q.pop();
			for(int i=head[u];i;i=e[i].nxt){
				if(vis[e[i].v]||e[i].f==e[i].c)continue;
				vis[e[i].v]=1,q.push(e[i].v),dep[e[i].v]=dep[u]+1;
			}
		}
	}
	int dfs(int u,int mx){
		//cerr<<u<<'\n';
		if(u==t)return mx;
		int sum=0;
		for(int i=now[u];i;i=e[i].nxt){
			now[u]=i;
			if(dep[u]+1!=dep[e[i].v]||e[i].c==e[i].f)continue;
			int flow=dfs(e[i].v,min(mx,e[i].c-e[i].f));
			sum+=flow,mx-=flow,e[i].f+=flow,e[i^1].f-=flow;
			if(!mx)break;
		}
		return sum;
	}
	inline void dinic(){
		while(1){
			//cerr<<1;
			bfs();
			int d=dfs(s,INT_MAX);
			if(d)ans+=d;
			else break;
		}
	}
	inline Dinic(){
		ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
		cnt=1;
		cin>>n>>m>>c;
		s=c+c+1,t=c+c+n;
		for(int i=1;i<=c;++i)cin>>p[i],add2(i,c+i,1),add2(c+i,c+c+p[i],5e5),add2(c+c+p[i],i,5e5);
		//1-c 入点 c+1-2c 出点 2c+1-2c+n 不受管辖
		for(int i=1;i<=m;++i){
			int u,v,w;
			cin>>u>>v>>w;
			if(p[w]==u)add2(c+w,c+c+v,5e5);
			else if(p[w]==v) add2(c+c+u,w,5e5);
		}
		dinic();
		cout<<ans<<'\n';
	}
}a;

int main() {
	ios::sync_with_stdio( 0 ), cin.tie( 0 ), cout.tie( 0 );
	return 0;
}
```
