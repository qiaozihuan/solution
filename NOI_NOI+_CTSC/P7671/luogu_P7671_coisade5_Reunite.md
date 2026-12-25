## 一
---

刚好 lxl 今天讲持久化数据结构，我们来开这题。

首先显然把树剖了，然后我们只需要考虑一条重链上的连续信息即可。定义 $dis(x,y)$ 为 $x$ 到 $y$ 的距离，$path_i$ 为 $y$ 到 $x$ 的路径上第 $i$ 个节点。

我们注意到，在 $y \rightarrow x$ 的这条树链上的每一条重链，从这一段的链头到链尾，到 $y$ 的距离改变一定是连续改变的，那么久很好维护了。

题目要我们求的即为： $\sum_{i=1}^{len} \frac{(i-1)ia_{path_i}}{2}=(\frac{i^2}{2}-\frac{i}{2})a_{path_i}$。即我们只需要维护一段连续的形如 $i^2a_i,ia_i$ 的和即可。

具体地，我们维护一个可持久化线段树，每个节点维护：$sl1,sl2,sr1,sr2,s,len$ 分别表示在该区间内从左到右 $\sum ia_i$，$\sum i^2a_i$，从右向左 $\sum ia_i$，$\sum i^2a_i$，以及区间和，区间长度。注意这里的 $i$ 可以认为是新编号的，即在区间内部是 $[1,len]$ 的。

合并是 naive 的，展开一下平凡，几个值相互转移即可。

## 二
---

本来要写标记永久化的，结果调了很久没有调出来，后来发现放宽后的空间是可以直接 $pushdown$ 的，所以我就写了 $pushdown$ 版本的。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#define mod 20160501
#define inv2 10080251
// #define int long long
using namespace std;

int n,m,tm,cnt,lascnt;
int a[100005];
int fa[100005];
int sz[100005];
int it[100005];
int ss[100005];
int son[100005];
int dep[100005];
int dfn[100005];
int out[100005];
int top[100005];
vector <int> g[100005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline void dfsfind(int u,int f){
	fa[u]=f;
	sz[u]=1;
	dep[u]=dep[f]+1;
	for(int v:g[u]){
		if(v==f) continue;
		dfsfind(v,u);
		sz[u]+=sz[v];
		if(sz[son[u]]<sz[v]) son[u]=v;
	}
	return ;
}

inline void dfstime(int u,int tp){
	top[u]=tp;
	dfn[u]=++tm;
	it[tm]=u;
	if(son[u]) dfstime(son[u],tp);
	for(int v:g[u]){
		if(v==fa[u]||v==son[u]) continue;
		dfstime(v,v);
	}
	out[u]=tm;
	return ;
}

inline int LCA(int x,int y){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		x=fa[top[x]];
	}
	return dep[x]<dep[y]?x:y;
}

inline int dis(int x,int y){return dep[x]+dep[y]-2*dep[LCA(x,y)];}

#define N 64000000

int tot;
int tg[N];
int lc[N];
int rc[N];
int rt[100005];
struct node{int sl1,sl2,sr1,sr2,s,len;};
node t[N];

node operator + (node p,node q){
	node tmp;
	tmp.len=p.len+q.len;
	tmp.s=(p.s+q.s)%mod;
	tmp.sl1=(p.sl1+q.sl1+1ll*q.s*p.len%mod)%mod;
	tmp.sr1=(q.sr1+p.sr1+1ll*p.s*q.len%mod)%mod;
	tmp.sl2=(p.sl2+q.sl2+2ll*q.sl1*p.len%mod+1ll*p.len*p.len%mod*q.s%mod)%mod;
	tmp.sr2=(q.sr2+p.sr2+2ll*p.sr1*q.len%mod+1ll*q.len*q.len%mod*p.s%mod)%mod;
	return tmp;
}

inline int build(int u,int l,int r){
	if(!u) u=++tot;
	if(l==r){
		int x=a[it[l]];
		t[u]={x,x,x,x,x,1};
		return tot;
	}
	int mid=(l+r)>>1;
	lc[u]=build(lc[u],l,mid);
	rc[u]=build(rc[u],mid+1,r);
	t[u]=t[lc[u]]+t[rc[u]];
	return u;
}

inline int clone(int u){
	tot++;
	lc[tot]=lc[u];
	rc[tot]=rc[u];
	tg[tot]=tg[u];
	t[tot]=t[u];
	return tot;
}

inline int asksum1(int l,int r){return (ss[r]-ss[l-1]+mod)%mod;}
inline int asksum2(int l,int r){return 1ll*(l+r)*(r-l+1)/2%mod;}

inline void down(int u,int x){
	tg[u]=(tg[u]+x)%mod;
	int len=t[u].len;
	t[u].s=(t[u].s+1ll*x*len%mod)%mod;
	t[u].sl1=(t[u].sl1+1ll*x*asksum2(1,len)%mod)%mod;
	t[u].sr1=(t[u].sr1+1ll*x*asksum2(1,len)%mod)%mod;
	t[u].sl2=(t[u].sl2+1ll*x*asksum1(1,len)%mod)%mod;
	t[u].sr2=(t[u].sr2+1ll*x*asksum1(1,len)%mod)%mod;
	return ;
}

inline void pushdown(int u){
	lc[u]=clone(lc[u]);
	rc[u]=clone(rc[u]);
	down(lc[u],tg[u]);
	down(rc[u],tg[u]);
	tg[u]=0;
	return ;
}

inline int updata(int u,int l,int r,int L,int R,int x){
	u=clone(u);
	if(L<=l&&r<=R){
		down(u,x);
		return u;
	}
	pushdown(u);
	int mid=(l+r)>>1;
	if(L<=mid) lc[u]=updata(lc[u],l,mid,L,R,x);
	if(R>mid) rc[u]=updata(rc[u],mid+1,r,L,R,x);
	t[u]=t[lc[u]]+t[rc[u]];
	return u;
}

inline node query(int u,int l,int r,int L,int R){
	if(L<=l&&r<=R) return t[u];
	pushdown(u);
	int mid=(l+r)>>1;
	if(L>mid) return query(rc[u],mid+1,r,L,R);
	if(R<=mid) return query(lc[u],l,mid,L,R);
	return query(lc[u],l,mid,L,R)+query(rc[u],mid+1,r,L,R);
}

inline void change(int x,int y,int d){
	cnt++;
	rt[cnt]=rt[lascnt];
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		rt[cnt]=updata(rt[cnt],1,n,dfn[top[x]],dfn[x],d);
		x=fa[top[x]];
	}
	if(dep[x]<dep[y]) swap(x,y);
	rt[cnt]=updata(rt[cnt],1,n,dfn[y],dfn[x],d);
	lascnt=cnt;
	return ;
}

struct Node{node t;int d;};

inline bool cmp(Node p,Node q){return p.d<q.d;}

inline int ask(int x,int y){
	int c=0,st=y;
	Node ttt[40];
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		node xx=query(rt[lascnt],1,n,dfn[top[x]],dfn[x]);
		int d1=dis(st,top[x]),d2=dis(st,x);
		if(d1>d2) swap(d1,d2),swap(xx.sl1,xx.sr1),swap(xx.sl2,xx.sr2);
		c++;
		ttt[c]={xx,d1};
		x=fa[top[x]];
	}
	if(dep[x]<dep[y]) swap(x,y);
	node xx=query(rt[lascnt],1,n,dfn[y],dfn[x]);
	int d1=dis(st,y),d2=dis(st,x);
	if(d1>d2) swap(d1,d2),swap(xx.sl1,xx.sr1),swap(xx.sl2,xx.sr2);
	c++;
	ttt[c]={xx,d1};
	sort(ttt+1,ttt+1+c,cmp);
	node tt=ttt[1].t;
	for(int i=2;i<=c;i++) tt=tt+ttt[i].t;
	int s=((tt.sl2-2ll*tt.sl1+tt.s+mod)%mod+(tt.sl1-tt.s+mod)%mod)%mod;
	return 1ll*s*inv2%mod;
}

signed main(){
	in(n),in(m);
	for(int i=1;i<=n;i++) ss[i]=(ss[i-1]+1ll*i*i%mod)%mod;
	for(int i=1;i<n;i++){
		int u,v;
		in(u),in(v);
		g[u].emplace_back(v);
		g[v].emplace_back(u);
	}
	for(int i=1;i<=n;i++) in(a[i]);
	dfsfind(1,0);
	dfstime(1,1);
	rt[0]=build(rt[0],1,n);
	int las=0;
	while(m--){
		int op,x,y;
		in(op);
		if(op==1){
			in(x),in(y);
			x^=las,y^=las;
			int der;
			in(der);
			change(x,y,der);
		}
		if(op==2){
			in(x),in(y);
			x^=las,y^=las;
			las=ask(x,y);
			printf("%lld\n",las);
		}
		if(op==3){
			in(x);
			x^=las;
			lascnt=x;
		}
	}

	return 0;
}
```
