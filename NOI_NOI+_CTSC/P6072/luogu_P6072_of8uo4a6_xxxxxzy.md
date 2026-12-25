[传送门](https://www.luogu.com.cn/problem/P6072)。

题目大意：求两条不相交路径的最大异或和。

首先，路径 $(u,v)$ 的异或和就相当于其到根亦或之和的前缀数组 $a$ 亦或之和，即 $a_u \oplus  a_v$。

把两条路径拆开，一条在子树内，一条在子树外。

令 $d_x= \max\limits_{u,v \in sub(x)} a_u \oplus a_v,g_x= \max\limits_{u,v \notin sub(x)} a_u \oplus a_v$

题目等价于求 $\max\limits_{i=1}^{n} (d_i+g_i)$。

首先，考虑求 $d_i$。

先不考虑子树外的限制，可以先求出全局最大的 $a_u \oplus a_v$，把点对 $(u,v)$ 记录下来。

容易发现，除了在 $(1,u)$ 或者 $(1,v)$ 路径上的点，$d_i$ 答案都是一样的为 $a_u \oplus a_v$。

所以只用对这两个点到根的路径上节点求 $d_i$。

分开考虑，从 $1$ 节点到 $v$ 节点 dfs 时，先遍历一个点所有除了包含路径的子树，把所有点插入 01Trie，最后再遍历包含路径的那棵子树。

这样就可以求出来每个点的 $d_i$。

code：
```cpp
inline void dfs(int x){
	T.ins(rt,a[x],31);tmp=max(tmp,T.qry(rt,a[x],31));
	for(int y:ed[x]) if(y!=fa[x]) dfs(y);
}
inline void solve1(int x,int son){
	if(x==0) return;f[x]=1;
	solve1(fa[x],x);d[x]=tmp;
	T.ins(rt,a[x],31);tmp=max(tmp,T.qry(rt,a[x],31));
	for(int y:ed[x]){
		if(y==son||y==fa[x]) continue;
		dfs(y);
	}
}
```

接着考虑求 $g_i$。

直观的，可以直接 dsu on tree，但是有两只 $\log$。

还是参考刚刚的过程，首先 $(1,v)$ 和 $(1,u)$ 的路径上的 $g_i$ 可以用刚刚的过程求出来。

至于其他的点，由于 $d_i$ 相同，只需要求出每个极大的不包含路径上的点子树根的 $g_i$ 就行。

我人傻，求出来所有符合要求的根后按子树大小从大到小排序跑 dfs 写的比较长。

时间空间均为 $O(n \log V)$。

code：
```cpp
#include <bits/stdc++.h>
//#define int long long
#define rep(i, x, y) for(int i = x; i <= y; ++i)
#define drep(i, x, y) for(int i = x; i >= y; --i)
#define IOS ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
#define pb push_back
#define pii pair<int,int>
#define mp(x, y) make_pair(x, y)
#define fi first
#define se second
#define ld lower_bound
#define ud upper_bound
#define mem(s) memset(s,0,sizeof(s))
#define ui unsigned
#define N 30005
#define ull unsigned long long
#define ll int
using namespace std;
int rt;
struct Trie{
	int cnt=0,ch[N*66][2];
	inline int newnode(){cnt++;ch[cnt][0]=ch[cnt][1]=0;return cnt;}
	inline void ins(int &p,ll x,int dep){
		if(!p) p=newnode();
		if(dep==-1) return;
		ins(ch[p][(x>>dep)&1],x,dep-1);
	}
	inline ll qry(int p,ll x,int dep){
		if(!p||dep==-1) return 0;
		bool f=(x>>dep)&1;
		if(ch[p][f^1]) return qry(ch[p][f^1],x,dep-1)+(1ll<<dep);
		return qry(ch[p][f],x,dep-1);
	}
	void clear(){rt=cnt=0;}
}T;
int n,fa[N],siz[N];
ll mx,x,y,z,tmp,res,d[N],g[N],a[N],f[N];
vector<int> ed[N];
vector<pii> G[N];
inline void dfs(int x){
	T.ins(rt,a[x],31);tmp=max(tmp,T.qry(rt,a[x],31));
	for(int y:ed[x]) if(y!=fa[x]) dfs(y);
}
inline void solve1(int x,int son){
	if(x==0) return;f[x]=1;
	solve1(fa[x],x);d[x]=tmp;
	T.ins(rt,a[x],31);tmp=max(tmp,T.qry(rt,a[x],31));
	for(int y:ed[x]){
		if(y==son||y==fa[x]) continue;
		dfs(y);
	}
}
inline void solve2(int x,int son){
	if(x==0) return;
	T.ins(rt,a[x],31);
	tmp=max(tmp,T.qry(rt,a[x],31));
	for(int y:ed[x]){
		if(y==son||y==fa[x]) continue;
		dfs(y);
	}
	g[x]=tmp;solve2(fa[x],x);
}
vector<int> S;
inline void dfs2(int x){
	siz[x]=1;
	for(int y:ed[x]){
		if(y==fa[x]) continue;
		dfs2(y),f[x]|=f[y];siz[x]+=siz[y];
	}
	if(!f[x]) S.pb(x); 
}
inline void dfs3(int x){
	if(f[x]) return;
	f[x]=1;
	for(int y:ed[x]){
		if(y!=fa[x]) dfs3(y),g[x]=max(g[x],g[y]);
	}
	T.ins(rt,a[x],31);
	g[x]=max(g[x],T.qry(rt,a[x],31));
}
inline void init(int x,int f){
	fa[x]=f;
	for(pii s:G[x]){
		int y=s.fi,z=s.se;
		if(y==f) continue;
		a[y]=a[x]^z;
		init(y,x);
	}
}
inline bool cmp(int x,int y){
	return (siz[x])>(siz[y]);
}
void calc(){
	dfs2(1);
	sort(S.begin(),S.end(),cmp);
	mem(f);
	for(int x:S) T.clear(),dfs3(x);
}
signed main(){
	IOS;
	cin>>n;
	rep(i,1,n-1) cin>>x>>y>>z,ed[x].pb(y),ed[y].pb(x),G[x].pb(mp(y,z)),G[y].pb(mp(x,z));
	x=y=z=0;
	init(1,0);
	memset(d,-1,sizeof(d));
	rep(i,1,n) T.ins(rt,a[i],31);
	rep(i,1,n){
		ll s=T.qry(rt,a[i],31);
		if(s>mx) mx=s,x=a[i],y=mx^a[i];
	}
	int px=0,py=0;
	rep(i,1,n){
		if(a[i]==x) px=i;
		if(a[i]==y) py=i;
	}
	T.clear();tmp=0;solve1(px,0);
	T.clear();tmp=0;solve1(py,0);
	T.clear();tmp=0;solve2(px,0);
	T.clear();tmp=0;solve2(py,0);
	T.clear();calc();
	rep(i,1,n) if(d[i]<0) d[i]=mx;
	g[1]=0;for(int y:ed[1]) g[1]=max(g[1],g[y]);
	ll ans=0;
	rep(i,1,n) ans=max(ans,d[i]+g[i]);
	cout<<ans;
}
```
