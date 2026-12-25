# 水提
首先想到把每个电影看作点，再以之间的关系连边，然后就是跑最小割计算贡献（正难则反嘛

# 具体来说
答案必定是 $sum-maxflow$

## 先考虑 $sum$
首先~~不~~难想出只有观赏体验为正的电影才有正贡献，也就是说，在没有电影之间关系的时候，我们只需要选贡献为正的电影看必定能获得最大体验值，所以意思是**我们选择观影体验为正的电影时，会获得相应的贡献**

所以我们的 $sum$ 就是所有正观影体验值之和
## 再考虑建图
首先我们用源点 $s$ 当为选这个点，汇点 $t$ 作为不选

那么就像上面说的**我们选择观影体验为正的电影时，会获得相应的贡献**

所以 $s$ 向所有观影体验为正的电影连容量为对应体验的边

然后是负体验的电影，我们可以把他们想象成**我们不选这些电影时，会获得相应体验的绝对值**

因为我们的 $sum$ 里本来就没加这些体验值，而选了后反而会减少对应的体验值，所以这些体验值为负的电影向s连容量对应体验值绝对值的边

但还有一种就是电影之间存在系列关系的电影，这也是本体重点

因为本来我们就不会去看负观影体验的电影，而正观影体验的电影我们本来就会贪心的想看，因此我们只把**由正观影体验的电影向其他电影这样的关系看作有用**（注意，这是单向的）

然后我们考虑，我们需要比较是单看这部电影再减去 $dXY$ 的体验值大还是这两部电影一起看体验值大

不难想出我们可以按关系将连个点连边（单向的!!!），容量为 $dXY$

为啥对呢

首先我们想想，上面说的两个要比较的东西在图中不就是割掉另一部电影与t连边还是割掉两个电影之间连边哪个小嘛

如果割了两个电影之间的连边，就说明不看另一部，否则，就是两部都看

那么，当流量能到达汇点，就说明我们有了负贡献，也就是最大流增加，也就是统计答案了

附上丑陋的代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll int
inline void write(ll x) {static ll sta[35];ll top = 0;do {sta[top++] = x % 10, x /= 10;} while (x);while (top) putchar(sta[--top] + 48);}
inline ll read() {ll x = 0, w = 1;char ch = 0;while (ch < '0' || ch > '9') {  if (ch == '-') w = -1;ch = getchar();}while (ch >= '0' && ch <= '9') {x = x * 10 + (ch - '0'); ch = getchar(); }return x * w; }
const ll N=5e4+20,M=2e6+10,inf=0x3f3f3f3f;
ll to[M<<1],nxt[M<<1],bh[N],w[M<<1],tot=1;
ll head[N],st[N];
ll s,t;
bool vis[N];
inline void add(ll u,ll v,ll z){
	to[++tot]=v;
	nxt[tot]=bh[u];
	w[tot]=z;
	bh[u]=tot;
	
	to[++tot]=u;
	nxt[tot]=bh[v];
	w[tot]=0;
	bh[v]=tot;
}
inline bool bfs(){
	memset(st,0,sizeof st);
	memcpy(head,bh,sizeof bh);
	queue<ll>q;
	q.push(s);
	vis[s]=1;
	st[s]=0;
	while(q.size()){
		ll u=q.front();q.pop();
		vis[u]=0;
		for(ll i=bh[u];i;i=nxt[i]){
			ll v=to[i];
			if(w[i]&&!st[v]&&v^s){
				st[v]=st[u]+1;
				if(v==t)return 1;
				if(!vis[v])vis[v]=1,q.push(v);
			}
		}
	}
	return st[t];
}
ll mxf=0;
ll dinic(ll u,ll flow){
	vis[u]=1;
	if(u==t){
		mxf+=flow;return flow;
	}
	ll zy=0;
	for(ll i=head[u];i&&zy<=flow;i=nxt[i]){
		ll v=to[i];head[u]=i;
		if(w[i]&&st[v]==st[u]+1&&(!vis[v]||v==t)){
			ll jb=dinic(v,min(w[i],flow-zy));
			w[i]-=jb;w[i^1]+=jb;
			zy+=jb;
		}
	}
	vis[u]=0;
	return zy;
}
ll n,m;
ll num=0;
int main(){
	n=read();m=read();
	s=0;t=n+1;
	for(ll i=1;i<=n;++i){
		ll val=read();
		if(val>0)add(s,i,val),num+=val;//只有正贡献才加上 
		else add(i,t,-val);//记得是绝对值 
		//正贡献连s，负贡献连t 
	}
	for(ll i=1;i<=m;++i){
		ll u=read(),v=read(),val=read();
		add(u,v,val);//单向关系，所以是单向边 
	}
	while(bfs()){
		vis[t]=1;
		while(vis[t]){
			memset(vis,0,sizeof vis);
			dinic(s,inf);
		}
	}
	if(num-mxf<=0)putchar('0');//小于0就取0 
	else write(num-mxf);
	return 0;
}
```

写了一个静校的题解，用词不准请见谅
