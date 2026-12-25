典型的建图思维题 ~~（确信~~

# 题意简化
给你 $m$ 个操作和一个序列，每个操作代价为 $$c_i$$，效果为将长度为 $$w_i$$ 的区间里的数增加或减少 $1$，求最少的代价让序列变成不降序列


---


# 解析
首先能想到差分，也就是说我们可以利用差分把这个序列转化一下，把每个操作变成把差分数组中一个数 $-1$，另一个数 $+1$，目标为让整个差分数组全非负

自然而然的，我们可以把 _一个数 $-1$，另一个数 $+1$_ 这种操作看为一种转移，正是流量的转移

所以我们可以利用无敌的、勇敢的、性感的、神秘的、迷人的、神气的、勤勉的、强势的、华丽的、激情的、可怕的、漂亮的、强大的算法——网络流来解决


---


# 具体实现
先预处理一个差分数组 $g$

如果 $g_i>0$，则源点（下称 $s$）向 $i$ 连一条流量为 $g_i$，费用为 $0$ 的边

反之，如果 $g_i<0$，则向汇点（下称$t$）连一条流量为 $-g_i$  ，费用为 $0$ 的边

之后用每一个操作连边（$u$->$v$,$u$ 为传出流量（$-1$）的那一个，$v$ 为接收流量（$+1$）的那一个），因为每种操作可以用无限次，所以连流量为 $inf$，费用为 $c_i$ 的边，用来进行流量的转移

最后跑费用流，剩下细节看注释

无解情况就是最大流小于连向t所有边流量上界之和的情况

# 为什么对
本人感性理解，欢迎大佬指正

首先 $s$ 向 $g_i>0$ 连是因为这一位最多可以贡献 $g_i$ 的流量且不为负，了解差分性质的都知道正确性显然

而 $g_i<0$ 向t连是因为这一位至少要 $-g_i$ 的流量才不为负，而根据最大流性质，当有解时，这些边一定最后都满流

其他边便是把每个操作变成流量的转移，这个总能理解吧

当t的入边没全部满流（也就是最大流小于连向t所有边流量上界之和，那必然无解

时间复杂度 $O(n^3m)$ 加一点点常数，稳过

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=600,inf=0x7f7f7f7f;
void write(ll x) {static ll sta[35];ll top = 0;do {sta[top++] = x % 10, x /= 10;} while (x);while (top) putchar(sta[--top] + 48);}
ll read() {ll x = 0, w = 1;char ch = 0;while (ch < '0' || ch > '9') {  if (ch == '-') w = -1;ch = getchar();}while (ch >= '0' && ch <= '9') {x = x * 10 + (ch - '0'); ch = getchar(); }return x * w; }
ll n,m;
ll a[N];
ll cfsz[N];//差分数组 
ll to[N*N],nxt[N*N],w[N*N],c[N*N],bh[N*N],tot=1;
ll head[N*N]; 
ll realflow,maxflow;
ll s=0,t=N;
void add(ll u,ll v,ll z,ll cost){
	  to[++tot]=v;
	  nxt[tot]=bh[u];
	  w[tot]=z;
	  c[tot]=cost;
	  bh[u]=tot;
	  if(v==t)realflow+=z;
//	  cout<<u<<" "<<v<<" "<<z<<" "<<cost<<endl;
	  to[++tot]=u;
	  nxt[tot]=bh[v];
	  w[tot]=0;
	  c[tot]=-cost;
	  bh[v]=tot;
}

ll dis[N<<1];
bool vis[N<<1];
bool spaf(){
	for(ll i=0;i<=t;i++){
		dis[i]=inf;vis[i]=0;
		head[i]=bh[i];
	}
	queue<ll>q;
	q.push(s);
	dis[s]=0;vis[s]=1;
	while(q.size()){
		ll u=q.front();
		q.pop();vis[u]=0;
		for(ll i=bh[u];i;i=nxt[i]){
			ll v=to[i];
			if(w[i]&&dis[v]>dis[u]+c[i]){
				dis[v]=dis[u]+c[i];
				if(!vis[v])vis[v]=1,q.push(v);
			}
		}
	}
	return dis[t]!=inf;
}
ll ans=0;
ll dinic(ll u,ll flow){
	vis[u]=1;
	if(u==t)return flow;
	ll zy=0;
	for(ll i=head[u];i&&zy<=flow;i=nxt[i]){
		ll v=to[i];head[u]=i;
		if(w[i]&&dis[v]==dis[u]+c[i]&&(v==t||!vis[v])){
			ll jb=dinic(v,min(flow-zy,w[i]));
			w[i]-=jb;w[i^1]+=jb;
			zy+=jb;ans+=jb*c[i];
		}
	}
	vis[u]=0;
	return zy;
}
int main(){
	n=read();m=read();
	for(ll i=1;i<=n;i++){
		a[i]=read();
		cfsz[i]=a[i]-a[i-1];
		if(cfsz[i]>=0)add(s,i,cfsz[i],0);
		else add(i,t,-cfsz[i],0);
	}
	add(s,n+1,inf,0);//小细节，因为加有费用边时，可能会加出界（u==n+1），但很明显也可以转移 ，所以要加这条边 
	for(ll i=1;i<=m;i++){
		char fh;ll fw,cost;
		cin>>fh>>fw>>cost;
		for(ll i=1;i+fw-1<=n;i++){
			if(fh=='+'){
				add(i+fw,i,inf,cost);
			}else add(i,i+fw,inf,cost);
		}
	}
	//加费用边 
	while(spaf()){
		vis[t]=1;
		while(vis[t]){
			memset(vis,0,sizeof vis);
			maxflow+=dinic(s,inf);
		}
	}
	if(maxflow==realflow)cout<<ans;//记得判无解 
	else cout<<-1;
	return 0;
}

```
还有，这是萌新第一篇网络流题解，julao们点个赞吧，谢谢
