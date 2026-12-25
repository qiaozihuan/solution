感觉是比较考对网络流理解的水紫。

读题后，我们发现几个关键信息：

1. 一个选手最多可以做 $t/r$ 道题。

2. 贪心的想，一个选手所产生的每一个罚时都会是 $r$ 的整数倍，因为他做完一道题后会尽可能快的写下一道题。

所以很快会有一个想法，我们可以先求出最多做题数，再求答案。

# 求最多做题数

求最多做题数很简单，建图方法如下：

由源点 $S$ 向每个选手连容量为 $t/r$ 的边，因为一个选手最多做 $t/r$ 道题。

再由每个选手向 ta 会做的题连 $1$ 容量的边。

最后由每到题向汇点 $T$ 连容量为 $1$ 的边，因为每道题只能做一次。

# 求最少罚时

我们可以把比赛时间看作总共 $t/r$ 个时间点，每个时间点所有的选手就都可以做题，每两个时间点间隔为 $r$。

我们先把 $S$ 向选手的边都断掉。

我们可以从第一个时间点开始，枚举 $i$，每个时间点由 $S$ 向每个选手连一条容量为 $1$ 费用为 $r \times i$，表示这个时候选手由一道题的做题机会且做完题后罚时为 $r \times i$。

每次枚举跑一边最小费用最大流，当最大流等于最大做题数时，说明此时已经做完了可以做的最多的题，且时间最少。

# 输出方案

我的方法很好理解。

我们先检查每一条选手向题目的连边，如果这条边满流，就说明该选手做了这道题。对每个选手开个 vector，把 ta 们做的题先存起来。

之后枚举 $S$ 连向选手的每条边。如果一条边满流，说明这个选手在该边添加的时间点开始做一道题，我们从该选手的 vector 里弹出来一个 ta 做过的题，做这道题的时间点为 **该边费用 $-r$**（因为添加费用为 $r\times i$ 边的时间点对应时间为 $r\times (i-1)$）。

最后输出就行，看代码。


```cpp
#include<bits/stdc++.h>
#define ll long long
void write(ll x) {static ll sta[35];ll top = 0;do {sta[top++] = x % 10, x /= 10;} while (x);while (top) putchar(sta[--top] + 48);}
ll read() {ll x = 0, w = 1;char ch = 0;while (ch < '0' || ch > '9') {  if (ch == '-') w = -1;ch = getchar();}while (ch >= '0' && ch <= '9') {x = x * 10 + (ch - '0'); ch = getchar(); }return x * w; }
using namespace std;
const ll N=1e4+10,M=2e6+10,inf=0x7f7f7f7f;
ll to[M<<1],nxt[M<<1],w[M<<1],c[M<<1],bh[N],tot=1;
ll head[N],dis[N];
bool vis[N];
inline void add(ll u,ll v,ll flow,ll cost){
	to[++tot]=v;
	nxt[tot]=bh[u];
	w[tot]=flow;
	c[tot]=cost;
	bh[u]=tot;
//	cout<<u<<' '<<v<<' '<<flow<<'\n';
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
}
ll n,m,r,tim,k;
struct edge{
	ll u,v;
}e[M];
//题目 i+n 
ll mxl;
void getmxf(){//求做题数 
	s=0;t=n+m+1;
	for(ll i=1;i<=k;i++){
		e[i].u=read(),e[i].v=read()+n;
		add(e[i].u,e[i].v,1,0);
	}
	for(ll i=1;i<=n;i++)add(s,i,tim/r,0);
	for(ll i=1;i<=m;i++)add(i+n,t,1,0);
	//因为是为了求最大流，直接把费用设为0跑就行 
	while(spaf()){
		vis[t]=1;
		while(vis[t]){
			memset(vis,0,sizeof vis);
			dic(s,inf);
		}
	}
	mxl=mxf;
	memset(bh,0,sizeof bh);
	tot=1;
	mxf=ans=0;
	//记得清空 
}
vector<ll>cz[N];
void getans(){//求最小罚时 
	s=0;t=n+m+1;
	ll now=0;
	for(ll i=1;i<=k;i++){
		add(e[i].u,e[i].v,1,0);
	}
	for(ll i=1;i<=m;i++)add(i+n,t,1,0);
	while(now<=tim&&mxf!=mxl){//枚举 
		now+=r;
		for(ll i=1;i<=n;i++){//直接加边就行，不用清空 
			add(s,i,1,now);
		}
		while(spaf()){
			vis[t]=1;
			while(vis[t]){
				memset(vis,0,sizeof vis);
				dic(s,inf);
			}
		}
	}
}

int main(){
	n=read();m=read();r=read();tim=read();k=read();
	getmxf(); 
	getans();
	cout<<mxl<<' '<<ans<<'\n';
	for(ll i=1;i<=n;i++){//枚举选手 
		ll u=i;
		for(ll j=bh[u];j;j=nxt[j]){
			ll v=to[j];
			if(v==s)continue;
			if(!w[j])cz[u].push_back(v-n);//做的题 
		} 
	}
	for(ll i=bh[s];i;i=nxt[i]){
		ll v=to[i];
		if(!w[i]){
			cout<<v<<' '<<cz[v].back()<<' '<<c[i]-r<<'\n';
			cz[v].pop_back();//记得弹出去 
		}
	}
	return 0;
}

```
