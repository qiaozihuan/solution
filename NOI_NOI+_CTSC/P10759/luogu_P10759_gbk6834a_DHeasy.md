显然你进入一个子树一定要能挣钱。所以如果目前手上的前无法让你在一个子树里挣钱的话，就不能进入这个子树。

于是可以维护 $f_u$ 表示在以 $u$ 为根的子树里挣钱需要的最少钱数。如果无论如何都无法在 $u$ 子树里挣钱，则 $f_u=+\infty$。

考虑如果有了 $f_u$ 之后怎么求答案，维护当前的钱数 $w$，以及一个小根堆。每次取最小的 $f_u$，若 $w\lt f_u$ 则没有节点可以挣钱了；否则去到 $u$，将 $u$ 的所有子节点加入小根堆，并令 $w\gets w+x_u$。

然后考虑如何求 $f_u$ 的值。一个暴力的想法是和求答案类似，每次动态的维护挣钱需要的最少钱数 $f_u$，然后对子节点的 $f$ 维护小根堆。若当前钱数 $w$ 不足 $f_v$ 的话，就要将 $f_u$ 增加 $f_v-w$。在任何时候若 $w\gt f_u$，直接搜索，此时 $f_u$ 就是在 $u$ 处挣钱的最小所需钱数。

可以借助下面的代码理解。

```cpp
inline void dfs(int u){
	for(auto v:e[u]) dfs(v);
	if(a[u]>0) return f[u]=0,void();
	int now=0; f[u]=-a[u];
	while(!q.empty()) q.pop();
	for(auto v:e[u]) q.push({f[v],v});
	while(!q.empty()){
		auto [x,id]=q.top(); q.pop();
		if(x==inf) break;
		if(now>=x) now+=a[id];
		else f[u]+=x-now,now=x+a[id];
		for(auto v:e[id]) q.push({f[v],v});
		if(now>f[u]) break;
	}
	if(now<=f[u]) f[u]=inf;
}
```

考虑优化这一个过程。一个重要结论是如果一个节点 $v$ 的祖先 $u$ 要走 $v$ 走过的子树，那他们走的顺序一定是一样的。所以可以不用重复走，直接存下节点 $v$ 走到哪里了，遍历 $u$ 时直接继承过来然后继续走。这部分可以用可并堆维护。

这样每个点只会被走 $\mathcal O(1)$ 次，时间复杂度根据实现有 $\mathcal O(n\log^2 n)$ 或 $\mathcal O(n\log n)$。

代码中的堆都是小根堆。

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define ll long long
#define fi first
#define se second
#define LL __int128
#define ull unsigned ll
using namespace std;
inline ll read(){
	ll res=0ll,f=1;
	char c;
	for(;(c=getchar())<'0'||c>'9';c=='-'?f=-f:0);
	while(c>='0' && c<='9') res=(res<<1) + (res<<3) + c-'0',c=getchar();
	return res*f;
}
inline ll Max(ll x,ll y){return x>y?x:y;}
inline ll Min(ll x,ll y){return x<y?x:y;}
inline void cmax(auto &x,auto y){x=Max(x,y);}
inline void cmin(auto &x,auto y){x=Min(x,y);}
/*-----------------*/
const int N=3e5+10; const ll inf=5e18;
int n,fa[N]; ll s,t,a[N],b[N],f[N]; vector<int> e[N];
struct cmp{bool operator () (int x,int y){return f[x]>f[y];}};
__gnu_pbds::priority_queue<int, cmp, __gnu_pbds::pairing_heap_tag> q[N];
struct P{ll x; int id;bool operator <(const P &p)const{return x>p.x;}};
priority_queue<P> Q;
inline void dfs(int u){
	for(auto v:e[u]) dfs(v);
	for(auto v:e[u]) q[u].push(v);
	if(a[u]>0) return;
	int now=0; f[u]=-a[u];
	while(!q[u].empty()){
		int id=q[u].top(); q[u].pop();
		// printf("%d %d\n",u,id);
		if(f[id]==inf) break;
		if(now>=f[id]) now+=b[id];
		else f[u]+=f[id]-now,now=f[id]+b[id];
		q[u].join(q[id]);
		if(now>f[u]) break;
	}
	if(now<=f[u]) f[u]=inf;
	else b[u]=now-f[u];
}
int main(){
	n=read();s=t=read();
	for(int i=1;i<=n;i++){
		a[i]=b[i]=read(),fa[i]=read();
		e[fa[i]].push_back(i);
	}
	for(auto u:e[0]) dfs(u);
	for(auto u:e[0]) Q.push({f[u],u});
	while(!Q.empty()){
		auto [x,id]=Q.top(); Q.pop();
		if(x>t) break; t+=a[id];
		for(auto v:e[id]) Q.push({f[v],v});
	}
	return !printf("%lld\n",t-s);
}
```
