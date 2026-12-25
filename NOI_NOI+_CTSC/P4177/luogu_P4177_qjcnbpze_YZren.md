这么好的最小割题竟然没有 vector 的题解，不妨让我写一篇吧。

# 思路

1. 如果没有租的话，其实就和 [P4174 \[NOI2006\] 最大获利](https://www.luogu.com.cn/problem/P4174)一样了，用户连源点（流量为收益），仓库连汇点（流量为成本），用户和仓库间流量为无穷大（避免被割了），跑最小割就好了。由于其他题解没有用 vector，一下便是最小割模版。

```cpp
struct edge{int to,val,id;}; vector<edge> vec[maxn];
inline bool bfs(){
	memset(dis,-1,sizeof(dis));
	queue<int> q; q.push(S); dis[S]=0;
	while(!q.empty()){
		int p=q.front(); q.pop();
		for(auto y:vec[p]) if(dis[y.to]==-1&&y.val) dis[y.to]=dis[p]+1,q.push(y.to);
	}
	memset(cur,0,sizeof(cur));
	return dis[T]!=-1;
}
inline int dfs(int x,int inc){
	if(x==T) return inc;
	int delta=inc;
	f(i,cur[x],(int)vec[x].size()-1){
		cur[x]=i;//当前弧优化
		if(vec[x][i].val&&dis[vec[x][i].to]==dis[x]+1){
			int d=dfs(vec[x][i].to,min(delta,vec[x][i].val));
			vec[x][i].val-=d; vec[vec[x][i].to][vec[x][i].id].val+=d;
			delta-=d; if(!d) dis[vec[x][i].to]=-1;
			if(!delta) break;
		}
	}
	return inc-delta;
}
inline void Dinic(){
	while(bfs()) ans-=dfs(S,LLONG_MAX);
	write(ans);
}
```

其中建图可以这么建。

```cpp
inline void add(int u,int v,int w){
	Uto=vec[u].size();//求v放得位置，方便找反边
	Vto=vec[v].size();
	vec[u].push_back({v,w,Vto});
	vec[v].push_back({u,0,Uto});
};
```

2. 考虑有租的情况，可以将中间的流量从无穷大改为租的费用，以下便是建图的代码（图可以参照 [zeb6666](https://www.luogu.com.cn/user/387585) 题解的图)。

```cpp
f(i,1,n){
		u=read(); v=read(); Uto=vec[S].size(); Vto=vec[i].size(); ans+=u;
		vec[S].push_back({i,u,Vto}); vec[i].push_back({S,0,Uto});
		f(j,1,v){
			w=read(); cost=read(); Uto=vec[i].size(); Vto=vec[n+w].size();
			vec[i].push_back({n+w,cost,Vto}); vec[w+n].push_back({i,0,Uto});
		}
	}
	f(i,1,m) u=read(),Uto=vec[i+n].size(),Vto=vec[T].size(),vec[i+n].push_back({T,u,Vto}),vec[T].push_back({i+n,0,Uto});
```

这样一个用 vector 的代码好了。

# Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
#define f(i,j,k) for(int i=j;i<=k;i++)
#define F(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
const int maxn=10000+10;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
inline void write(int x){
	if(x<0) {x=~(x-1); putchar('-');}
	if(x>9) write(x/10);
	putchar(x%10+'0');
}
int n=read(),m=read(),S=0,T=n+m+1,cur[maxn],dis[maxn],Uto,Vto,u,v,w,cost,ans;
struct edge{int to,val,id;}; vector<edge> vec[maxn];
inline bool bfs(){
	memset(dis,-1,sizeof(dis));
	queue<int> q; q.push(S); dis[S]=0;
	while(!q.empty()){
		int p=q.front(); q.pop();
		for(auto y:vec[p]) if(dis[y.to]==-1&&y.val) dis[y.to]=dis[p]+1,q.push(y.to);
	}
	memset(cur,0,sizeof(cur));
	return dis[T]!=-1;
}
inline int dfs(int x,int inc){
	if(x==T) return inc;
	int delta=inc;
	f(i,cur[x],(int)vec[x].size()-1){
		cur[x]=i;
		if(vec[x][i].val&&dis[vec[x][i].to]==dis[x]+1){
			int d=dfs(vec[x][i].to,min(delta,vec[x][i].val));
			vec[x][i].val-=d; vec[vec[x][i].to][vec[x][i].id].val+=d;
			delta-=d; if(!d) dis[vec[x][i].to]=-1;
			if(!delta) break;
		}
	}
	return inc-delta;
}
inline void Dinic(){
	while(bfs()) ans-=dfs(S,LLONG_MAX);
	write(ans);
}
inline void work(){
	f(i,1,n){
		u=read(); v=read(); Uto=vec[S].size(); Vto=vec[i].size(); ans+=u;
		vec[S].push_back({i,u,Vto}); vec[i].push_back({S,0,Uto});
		f(j,1,v){
			w=read(); cost=read(); Uto=vec[i].size(); Vto=vec[n+w].size();
			vec[i].push_back({n+w,cost,Vto}); vec[w+n].push_back({i,0,Uto});
		}
	}
	f(i,1,m) u=read(),Uto=vec[i+n].size(),Vto=vec[T].size(),vec[i+n].push_back({T,u,Vto}),vec[T].push_back({i+n,0,Uto});
	Dinic();
}
signed main(){work();return 0;}
```
