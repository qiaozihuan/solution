# 水

第一眼看上去就想到 [p4174](https://www.luogu.com.cn/problem/P4174)，就是求净利润，主要考点是我们要理解最小割求这类问题的原理，想明白就是水题一堆了。

# 正片开始

题意就不解释了，这题和 p4174 唯一不同的地方就是加了一个奇奇怪怪的租用操作，如果没有这个操作，问题就很好办了，就是一个十分简单的划分问题，建图大概长下面这样（$x$ 为工作，$y$ 为机器）。

![](https://cdn.luogu.com.cn/upload/image_hosting/zi3ldjso.png)

具体思路有点像小 M 的作物，把工作当成一种划分关系，再去掉机器与 $s$ 的连边（因为没有贡献，把机器到 $t$ 连边割掉就相当于选了该机器，花了一些钱，事实上可以想成：**不选这个机器，就有一定贡献**）。

但加上这个“租用”操作后怎么做呢？

这便是本题难点，也就是考验对最小割用途的理解了。

## 正确做法

首先上面的模型肯定有用，也就是在上面修修改改。

让我们想一下租用的本质。思考下就会发现，当我们买了这个机器，就不会再任何工作中租这个机器了，当我们不卖这台机器，就需要我们在工作中租用。

把上面的转化成最小割模型，就变成：**不割 $y\to t$ 的边，就要把所有到 $y$ 的边割掉，否则，就把 $y\to t$ 的边割掉**，也就是，我们把图变成这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/whwcx2l8.png)

这样做的话，我们要么把所有工作到该机器的边割掉（租用），要么割掉该机器与 $t$ 的连边（买下机器），根据最小割定义，上述成立。

以这个方法建图，就可以通过本题（因为是个二分图，dinic 大法很快）。

建注释：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll int
inline void write(ll x) {static ll sta[35];ll top = 0;do {sta[top++] = x % 10, x /= 10;} while (x);while (top) putchar(sta[--top] + 48);}
inline ll read() {ll x = 0, w = 1;char ch = 0;while (ch < '0' || ch > '9') {  if (ch == '-') w = -1;ch = getchar();}while (ch >= '0' && ch <= '9') {x = x * 10 + (ch - '0'); ch = getchar(); }return x * w; }
const ll N=5e3+10,M=2e6+10,inf=0x3f3f3f3f;
ll to[M<<1],nxt[M<<1],w[M<<1],bh[N],tot=1;
ll head[N],st[N];
bool vis[N];
inline void add(ll u,ll v,ll z){
	to[++tot]=v;
	nxt[tot]=bh[u];
	w[tot]=z;
	bh[u]=tot;
//	cout<<u<<" "<<v<<" "<<z<<'\n';
	to[++tot]=u;
	nxt[tot]=bh[v];
	w[tot]=0;
	bh[v]=tot;
}
ll s,t;
inline bool bfs(){
	for(ll i=s;i<=t;i++){
		head[i]=bh[i];
		st[i]=0;
	}
	queue<ll>q;
	q.push(s);
	st[s]=0;vis[s]=1;
	while(q.size()){
		ll u=q.front();q.pop();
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
//引以为傲的dinic板子 ，我几乎把简单的优化都写上了
ll n,m,sum=0;
int main(){
	//这里sum只加上能赚的，因为求净利润 
	n=read();m=read();
	s=0;t=n+m+1;
	for(ll i=1;i<=n;i++){
		ll u=i;
		ll val=read(),q=read();
		sum+=val;
		add(s,u,val);//s->x 
		while(q--){
			ll v=read(),cost=read();
			v=v+n;
			add(u,v,cost);//x->y
		}
	}
	for(ll i=1;i<=m;i++){
		ll u1=i+n;
		ll cost=read();
		add(u1,t,cost); //y->t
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
	// track complete 
}
```

goodbye，简单 wll 题。

# 补录

上传成功后才发现还有一种思考方式就是把这题想成**最大权闭合子图**，不过我这个主体以最小割的想法因该没问题
