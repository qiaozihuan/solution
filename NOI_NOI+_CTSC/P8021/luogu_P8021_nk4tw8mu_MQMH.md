一道没什么太大难度的建模题，不过对于线段树优化建图不熟悉的可能会一开始想不到。

# 题面解释

意思是你可以任意安排小偷在 ta 出现时间范围中的任意时间段出现（黑社会警察），每个时间段最多只能拦住一个小偷，第 $i$ 个小偷拦截后可以保住 $c_i$ 的钱，问你最多保住多少钱。（神经）

# part1 暴力建图

相信学过网络流的都看得出来，我们可以把每个小偷看成一个流量，也就是源点 $s$ 向 ta 连 $1$ 容量的边，每个时间段向汇点 $t$ 连容量为 $1$ 的边，每个小偷在向他出现时间段内的所有时间段连边。

我们再把 $s$ 到小偷 $i$ 的边费用设为 $c_i$，这样的话，流量能流到 $t$ 的小偷就相当于自投罗网，被捕获，获得 $c_i$ 的费用，流不到 $t$ 就是漏网之鱼，不管了（根据流量守恒定律，跑不到 $t$ 会自己回来）。跑个最大费用最大流就行了。

以上暴力建图太过简单，不解释。但这么建图有一个问题，边数是 $n^2$ 的，就算在二分图上 dinic $O( \sqrt{n}m)$ 的复杂度下也会爆。那有什么方法减少连边数呢？

# part2 线段树优化

线段树优化建图基本上是在处理所有对连续区间建边的通法，本题也一样。

回到对出现时间区间建图这一步，我们先将整个时间段序列（$1 \sim 5000$），处理成一颗线段树，线段树叶子结点向 $t$ 连容量为 $1$ 的边，父亲节点向儿子节点连容量为 $inf$ 的边。

在向区间建边时，我们就像在普通线段树上查找区间一样，向满足 $ql \le l \land r \le qr$（$ql,qr$ 为查找区间，$l,r$ 为当前节点代表的区间）的节点连边。

我们都知道，线段树查找区间过程中至多查到 $\log n$ 级别的节点数，也就是说原本 $n^2$ 级别的边数缩减为 $n \log n$，可以通过本题。

下面给不熟悉线段树优化建图的 oier 解释下。我们向一个节点建边后，这个节点的流量可以顺着这个节点往下，一直到叶子节点，可以想象成一个线段树 pushdown 的过程，把流量传下去。到叶子节点后，因为每个叶子向 $t$ 连 $1$ 容量的边，代表每个叶子所代表的时间段可以抓一个小偷。在这颗线段树上跑最大流的过程就相当于从上面到叶子节点的流量不停地找没满流的叶子结点到 $t$ 的边，这样既保证本来只能在区间内的流量不跑出去，也保证了边数缩减为 $n \log n$ 级别。

细节：这里我们用的是**时间段**，并非**时间点**，所以我们可以把所有小偷出现时间点区间的 $r$ 减去 $1$ 来代表时间段。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll int
#define i8 __int128
void write(ll x) {static ll sta[35];ll top = 0;do {sta[top++] = x % 10, x /= 10;} while (x);while (top) putchar(sta[--top] + 48);}
inline ll read() {ll x = 0, w = 1;char ch = 0;while (ch < '0' || ch > '9') {  if (ch == '-') w = -1;ch = getchar();}while (ch >= '0' && ch <= '9') {x = x * 10 + (ch - '0'); ch = getchar(); }return x * w; }
const ll N=5e4+10,M=2e6+10,inf=0x3f3f3f3f,fz=2e4+10;
ll to[M<<1],nxt[M<<1],w[M<<1],c[M<<1],bh[N],tot=1;
ll head[N],dis[N];
bool vis[N];
inline void add(ll u,ll v,ll flow,ll cost){
	to[++tot]=v;
	nxt[tot]=bh[u];
	w[tot]=flow;
	c[tot]=cost;
	bh[u]=tot;

	to[++tot]=u;
	nxt[tot]=bh[v];
	w[tot]=0;
	c[tot]=-cost;
	bh[v]=tot;
}
ll s,t;
inline bool spaf(){
	for(ll i=0;i<=t;i++){
		vis[i]=0;head[i]=bh[i];
		dis[i]=inf;
	}
	queue<ll>q;
	vis[s]=1;dis[s]=0;
	q.push(s);
	while(q.size()){
		ll u=q.front();q.pop();
		vis[u]=0;
		for(ll i=bh[u];i;i=nxt[i]){
			ll v=to[i];
			if(w[i]&&dis[u]+c[i]<dis[v]){
				dis[v]=dis[u]+c[i];
				if(!vis[v]){
					vis[v]=1;
					q.push(v);
				}
			}
		}
	}
	return dis[t]!=inf;
}
ll ans,mxf;
ll dic(ll u,ll flow){
	vis[u]=1;
	if(u==t){
		mxf+=flow;
		return flow;
	}
	ll zy=0;
	for(ll i=head[u];i&&flow;i=nxt[i]){
		ll v=to[i];head[u]=i;
		if(w[i]&&(!vis[v]||v==t)&&dis[v]==dis[u]+c[i]){
			ll jb=dic(v,min(w[i],flow));
			w[i]-=jb;w[i^1]+=jb;
			zy+=jb;flow-=jb;
			ans+=jb*c[i];
			if(!flow)break;
		}
	}
	vis[u]=0;
	return zy;
}//普通dinic 
ll n;
struct segatree{
	#define ls(u) (u<<1)
	#define rs(u) (u<<1|1)
	void build(ll u,ll l,ll r){
		if(l==r){
			add(u,t,1,0);
			return;
		}
		ll mid=(l+r)>>1;
		add(u,ls(u),inf,0),add(u,rs(u),inf,0);
		build(ls(u),l,mid);build(rs(u),mid+1,r);
	}
	void find(ll u,ll l,ll r,ll ql,ll qr,ll id){
		if(ql<=l&&r<=qr){
			add(fz+id,u,1,0);return;
		}
		ll mid=(l+r)>>1;
		if(ql<=mid)find(ls(u),l,mid,ql,qr,id);
		if(qr>mid)find(rs(u),mid+1,r,ql,qr,id);
	}
}jb;//普通segatree 
int main(){
	n=read();
	s=0;t=fz+n+1;
	jb.build(1,1,4999);//r-1
	for(ll i=1;i<=n;i++){
		ll l=read(),r=read(),val=read();
		add(s,i+fz,1,-val);//最大费用最大流取反 
		jb.find(1,1,4999,l,r-1,i);//r-1
	}
	while(spaf()){
		vis[t]=1;
		while(vis[t]){
			memset(vis,0,sizeof vis);
			dic(s,inf);
		}
	}
	cout<<-ans;//取反 
}
```


代码
