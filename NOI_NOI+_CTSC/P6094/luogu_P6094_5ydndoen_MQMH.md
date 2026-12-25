~~很明显是大水题啊...~~

主要考验对最小割的理解。

在看完题后，我们要对题目有个基本的理解，那便是**我们的目标**，这是解决所有网络流问题的基本，你解不出来的网络流题都是没有明确目标，目标是建图之本。

本题的目标为：**以最小代价使南南（下称 $S$ 集合）与强强（下称 $T$ 集合）买的房子隔开**。

在这里，我们很容易想到把**隔开**这一目的变为**割断**，也觉是说，我们有一个基本的想法：**把这个网格图建成图，每个房子为点，相邻点之间连容量为在那建墙的代价的边，在图上把 $S$ 集合与 $T$ 集合的点全隔开，就是跑最小割**。

这个基本思想有了事实上就很简单了，剩下的就是对最小割的基本理解了。

我们把每个房子分成在 $S$ 集合或在 $T$ 集合中，如果南南能买的的房子在 $T$ 集合，相当于没买，对于强强能买的房子也一样。

我们由源点（下称 $s$）向南南能买的房子连容量为房子价格的边，相当于划分在 $S$ 集合内就能获得相应贡献。一样的，我们把强强能买的的房子向汇点（下称$t$）连容量为房子价格的边，表示划分到 $T$ 集合能获得相应贡献。

这时候再跑最小割，相当于比较割三种东西的优劣性。

1. 割掉 $S$ 集合里房子与 $s$ 的连边，划分到 $T$ 集合，相当于不买。

2. 割掉 $T$ 集合里房子与 $t$ 的连边，也相当于不买。

3. 割掉 $S$ 集合的点与 $T$ 集合的点之间的边，相当于建墙.

很明显，只要对最小割理解到位，肯定能想明白。

在这里，最小割就是比较贡献的一种手段。

看代码：


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll int
#define i8 __int128
void write(ll x) {static ll sta[35];ll top = 0;do {sta[top++] = x % 10, x /= 10;} while (x);while (top) putchar(sta[--top] + 48);}
ll read() {ll x = 0, w = 1;char ch = 0;while (ch < '0' || ch > '9') {  if (ch == '-') w = -1;ch = getchar();}while (ch >= '0' && ch <= '9') {x = x * 10 + (ch - '0'); ch = getchar(); }return x * w; }
const ll N=5e4+10,M=2e6+10,inf=0x3f3f3f3f;
ll to[M<<1],nxt[M<<1],w[M<<1],bh[N],tot=1;
ll from[M<<1];
ll bj[M<<1];
ll head[N],st[N];
bool vis[N];
inline void add(ll u,ll v,ll z){
	to[++tot]=v;
	nxt[tot]=bh[u];
	w[tot]=z;
	bh[u]=tot;
	bj[tot]=1;
	from[tot]=u;
//	cout<<u<<" "<<v<<" "<<z<<'\n';
	to[++tot]=u;
	nxt[tot]=bh[v];
	w[tot]=0;
	bh[v]=tot;
	bj[tot]=0;
	from[tot]=v;
}
ll s,t;
inline bool bfs(){
	for(ll i=s;i<=t;i++){
		head[i]=bh[i];
		vis[i]=0;
		st[i]=0;
	}
	queue<ll>q;
	q.push(s);
	st[s]=0;vis[s]=1;
	while(q.size()){
		ll u=q.front();q.pop();
//		cout<<u<<'\n';
		vis[u]=0;
		for(ll i=bh[u];i;i=nxt[i]){
			ll v=to[i];
			if(w[i]&&!st[v]&&v!=s){
				st[v]=st[u]+1;
				if(!vis[v]){
					vis[v]=1;
					q.push(v);
				}
			}
		}
	}
	return st[t];
}
ll mxf=0;
ll dic(ll u,ll flow){
//	cout<<u<<" "<<flow<<'\n';
	vis[u]=1;
	if(u==t){
		mxf+=flow;return flow;
	}
	ll zy=0;
	for(ll i=head[u];i&&flow;i=nxt[i]){
		ll v=to[i];head[u]=i;
		if(w[i]&&(!vis[v]||v==t)&&st[v]==st[u]+1){
			ll jb=dic(v,min(w[i],flow));
			w[i]-=jb,w[i^1]+=jb;
			zy+=jb;flow-=jb;
			if(!flow)break;
		}
	}
	vis[u]=0;
	return zy;
}
//dinic板子 
ll n,m;
ll id(ll i,ll j){
	return (i-1)*m+j;
}
ll sum=0;
int main(){
	n=read();m=read();
	s=0;t=n*m+1;
	for(ll i=1;i<=n;i++){
		for(ll j=1;j<=m;j++){
			ll u=id(i,j);
			ll val=read();
			if(val>0)add(s,u,val),sum+=val;
			if(val<0)add(u,t,-val),sum+=-val;//记得取反 
		}
	}
	for(ll i=1;i<n;i++){
		for(ll j=1;j<=m;j++){
			ll val=read();
			ll u=id(i,j),v=id(i+1,j);
			add(u,v,val);add(v,u,val);//双向边 
		}
	}
	for(ll i=1;i<=n;i++){
		for(ll j=1;j<m;j++){
			ll val=read();
			ll u=id(i,j),v=id(i,j+1);
			add(u,v,val);add(v,u,val);//双向边 
		}
	}
	while(bfs()){
		vis[t]=1;
		while(vis[t]){
			memset(vis,0,sizeof vis);
			dic(s,inf);
		}
	}
	write(sum-mxf);
	return 0;
	//水水水 
}
```
