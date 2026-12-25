关于我在赛场被我当时的低脂板子卡常没 ac 这件事......

事实上是一道非常简单的题目（首先最小割看得出来吧）。

相信看完题目后我们发现，**边都是由分部支配的**，所以我们想割边就变成了割点。那我们又如何把分部当做点呢？

然后就有一种自然而然的想法，想要割掉一个分部的情况下把与它关系的所有边去除，怎么办？

# 做法

事实上很简单，我们要割点，先把每个分部拆成**出点**与**入点**（下文称点 $u$ 的入点为 $ui$，出点为 $uo$），$ui \to uo$ 容量为 $1$ 的边用来割没问题，再把每个原本的火车站当做点，每个火车站 $v$ 连每个办公室在它身上（好奇怪的说法）的分部 $u$ 两条边，分别为 $v \to ui$ 和 $uo \to v$ 流量为 $inf$。

对于每条边 $ x \to v$ 为 $u$ 分部管控，如果 $p_u=x$，连 $uo \to v$，否则，$p_u$ 一定等于 $v$，连 $x \to ui$（流量都为 $inf$）。

# 为什么

我们理解一下，我们把每个火车站看做是一个中转的点，当这个点有流量时，就会把流量传给在它身上的分部 $u$ 的 $ui$ 或者自己流到其他火车站分部入点，它的流量来自 $uo$ 或其他火车站分部出点。而所有分部流量来自自己火车站或其他火车站。

当我们割掉一个 $ui \to uo$ 时，与 $u$ 关联的所有边不能给这个车站和这个车站上其他的分部贡献流量，因为流不出去。而火车站就是可以把一些自己分部**出点**的流量给自己或给自己别的分部。当一个分部 $u$ 的 $ui \to uo$ 被割，它的 $uo$ 就没有流量了，就是与它关联的所有边和它与自己火车站的联系都无用了，理解下。

虽然这是个**奇奇怪怪的二分图**，但 dinic 复杂度还是 $O( \sqrt{n} m)$ 的，所以能过。

看看代码:


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll int
inline void write(ll x) {static ll sta[35];ll top = 0;do {sta[top++] = x % 10, x /= 10;} while (x);while (top) putchar(sta[--top] + 48);}
inline ll read() {ll x = 0, w = 1;char ch = 0;while (ch < '0' || ch > '9') {  if (ch == '-') w = -1;ch = getchar();}while (ch >= '0' && ch <= '9') {x = x * 10 + (ch - '0'); ch = getchar(); }return x * w; }
const ll N=5e5+10,M=5e6+10,inf=0x3f3f3f3f;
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
ll n,m,c;
ll p[N];
int main(){
	n=read();m=read();c=read();
	s=0;t=c*2+n+1;
	add(s,1,inf);
	add(n,t,inf);
	for(ll i=1;i<=c;i++){
		p[i]=read();
		ll u=p[i];
		ll vi=n+i,vo=n+i+c;
		add(u,vi,inf);
		add(vo,u,inf);
		add(vi,vo,1);
	}
	for(ll i=1;i<=m;i++){
		ll u=read(),v=read(),r=read();
		if(r<=c){
			if(u==p[r]){
				ll uo=n+r+c,vi=v;
				add(uo,vi,inf);
			}else{
				ll vi=n+r,uo=u;
				add(uo,vi,inf);
			}
		}else{
			add(u,v,inf);
		}
	}
	while(bfs()){
		vis[t]=1;
		while(vis[t]){
			memset(vis,0,sizeof vis);
			dic(s,inf);
		}
	}
	cout<<mxf;
	return 0;
}
```

这里注意，这题有点卡常，所以建议好好看看我的板子。

还有，Echoes of Memoria 真好听（Ludicin 最棒了）。
