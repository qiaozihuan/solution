# 前言
好难，怎么想到的树上差分。
# 思路
首先我们考虑对于 $1$ 操作进行分类讨论。

- 如果 $y$ 在 $x$ 的子树外部，我们对于子树内的一个点 $i$ 的值要加上 $dis_{i,y}$，然后求出 $i,y$ 的最近公共祖先 $f$ 那么对于每一个点 $i$ 都是加上 $dis_i+dis_y-2\times dis_f$ 那么相当于把每一个 $a_i$ 加上 $dis_y-2\times dis_f$ 然后把 $dis_i$ 的系数加一。
- 对于在子树内的，我们发现用上面的方法不太好做，所以我们考虑。

考虑换一个方法维护，我们考虑维护 $d_i$ 表示 $a_i-a_{fa_i}$ 的值然后我们的真实值 $a_i$ 就表示成 $\sum d_i$ 其中 $i$ 为 $rt\sim x$ 的路径上的点，然后我们再对于第一个操作分类讨论。
- 如果 $y$ 在 $x$ 的子树外部，那么我们对于子树内的所有点 $i$ 的 $d_i$ 都要加上 $w_i$ 其中 $w_i$ 表示 $i,fa_i$ 之间的边的长度，然后对于 $x$ 加上 $dis_{x,y}$ 的长度即可。
- 如果 $y$ 在子树内部，我们发现对于 $x\to y$ 这条边上的点（不包括 $x$）$i$ 的 $d_i$ 都要减去 $w_i$ 因为这些点都是往下走的，所以会比他们的父亲少走一条 $i\to fa_i$ 的边的边权，然后我们发现这个子树内的其他点的值和上面的变化方法是一样的。

再来想想查询怎么查，我们发现对于 $i\to fa_i$ 这一条边会被加上 $siz_i$ 这么多次，然后对于 $x\to rt$ 这一段的和会被算上 $siz_x$ 次，所以我们直接查询 $rt\to x$ 的 $d_i$ 之和以及 $x$ 子树中 $i$ 的 $d_i\times siz_i$ 和，这个直接树剖套线段树即可。
# 代码
```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include <ext/rope>
using namespace __gnu_pbds;
using namespace std;
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;i++)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define int long long
#define fire signed
#define il inline
template<class T> il void print(T x) {
	if(x<0) printf("-"),x=-x;
	if (x > 9) print(x / 10);
	putchar(x % 10 + '0');
}
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
const int N=5e5+10;
struct node{
	int l,r;
	int ds,ssw,d,sw;
	int tag;
}tr[N<<2];
void up(int x) {
	tr[x].ds=tr[x<<1].ds+tr[x<<1|1].ds;
	tr[x].ssw=tr[x<<1].ssw+tr[x<<1|1].ssw;
	tr[x].d=tr[x<<1].d+tr[x<<1|1].d;
	tr[x].sw=tr[x<<1].sw+tr[x<<1|1].sw;
}
int mp[N],siz[N],w[N];
void build(int u,int l,int r) {
	tr[u]={l,r};
	if(l==r) {
		tr[u].ssw=siz[mp[l]]*w[mp[l]];
		tr[u].sw=w[mp[l]];
		return;
	}
	int mid=l+r>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	up(u);
}
void work(int x,int k) {
	tr[x].ds+=tr[x].ssw*k;
	tr[x].d+=k*tr[x].sw;
	tr[x].tag+=k;
}
void down(int x) {
	if(tr[x].tag) {
		work(x<<1,tr[x].tag);
		work(x<<1|1,tr[x].tag);
		tr[x].tag=0;
	}
}
void modify(int u,int l,int r,int k) {
	if(l>r) return;
	if(tr[u].l>=l&&tr[u].r<=r) {
		work(u,k);
		return;
	}
	int mid=tr[u].l+tr[u].r>>1;
	down(u);
	if(mid>=l) modify(u<<1,l,r,k);
	if(mid<r) modify(u<<1|1,l,r,k);
	up(u);
}
int Ans(int u,int l,int r) {
	if(tr[u].l>=l&&tr[u].r<=r) return tr[u].ds;
	int mid=tr[u].l+tr[u].r>>1,res=0;
	down(u);
	if(mid>=l) res=Ans(u<<1,l,r);
	if(mid<r) res+=Ans(u<<1|1,l,r);
	return res;
}
int Ans1(int u,int l,int r) {
	if(tr[u].l>=l&&tr[u].r<=r) return tr[u].d;
	int mid=tr[u].l+tr[u].r>>1,res=0;
	down(u);
	if(mid>=l) res=Ans1(u<<1,l,r);
	if(mid<r) res+=Ans1(u<<1|1,l,r);
	return res;
}
int dfn[N],son[N],tot;
int dep[N],fat[N];
vector<pair<int,int>>v[N];
int f[N][20],dis[N];
void dfs(int x,int fa) {
	dep[x]=dep[fa]+1;
	siz[x]=1;
	fat[x]=fa;
	f[x][0]=fa;
	for(auto to:v[x]) {
		if(to.first==fa) continue;
		w[to.first]=to.second;
		dis[to.first]=dis[x]+to.second;
		dfs(to.first,x);
		siz[x]+=siz[to.first];
		if(siz[to.first]>siz[son[x]]) son[x]=to.first;
	}
}
int top[N];
void dfs1(int x,int h) {
	top[x]=h;
	dfn[x]=++tot;
	mp[tot]=x;
	if(!son[x]) return;
	dfs1(son[x],h);
	for(auto to:v[x]) if(!dfn[to.first]) dfs1(to.first,to.first);
}
int n,q;
void gai(int x,int y,int k) {
	while(top[x]!=top[y]) {
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		modify(1,dfn[top[x]],dfn[x],k);
		x=fat[top[x]];
	}
	if(dfn[x]>dfn[y]) swap(x,y);
	modify(1,dfn[x],dfn[y],k);
}
void init() {
	rep(j,1,19) {
		rep(i,1,n) f[i][j]=f[f[i][j-1]][j-1];
	}
}
int get1(int x,int y) {
	int res=0;
	while(top[x]!=top[y]) {
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		res+=Ans1(1,dfn[top[x]],dfn[x]);
		x=fat[top[x]];
	}
	if(dfn[x]>dfn[y]) swap(x,y);
	res+=Ans1(1,dfn[x],dfn[y]);
	return res;
}
int lca(int x,int y) {
	if(dep[x]>dep[y]) swap(x,y);
	rep1(i,19,0) if(dep[f[y][i]]>=dep[x]) y=f[y][i];
	if(x==y) return x;
	rep1(i,19,0) if(f[x][i]!=f[y][i]) x=f[x][i],y=f[y][i];
	return f[x][0];
}
void modify1(int u,int x,int k) {
	if(tr[u].l==tr[u].r) {
		tr[u].d+=k;
		tr[u].ds+=k*siz[mp[tr[u].l]];
		return;
	}
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(mid>=x) modify1(u<<1,x,k);
	else modify1(u<<1|1,x,k);
	up(u);
}
void solve() {
	in(n),in(q);
	rep(i,2,n) {
		int x,z;
		in(x),in(z);
		v[x].pb({i,z});
		v[i].pb({x,z});
	}
	dfs(1,0);
	dfs1(1,1);
	init();
	build(1,1,n);
	while(q--) {
		int opt;
		in(opt);
		if(opt==1) {
			int x,y;
			in(x),in(y);
			int ff=lca(x,y);
			if(ff==x) {
				modify(1,dfn[x]+1,dfn[x]+siz[x]-1,1);
				int cha=dep[y]-dep[x]-1,p=y;
				rep1(i,19,0) {
					if((cha>>i)&1) {
						p=f[p][i];
					}
				}
				if(x!=y) gai(y,p,-2);
				int kk=dis[x]+dis[y]-2*dis[ff];
				modify1(1,dfn[x],kk);
			}else {
				modify(1,dfn[x]+1,dfn[x]+siz[x]-1,1);
				int ff=lca(x,y);
				int kk=dis[x]+dis[y]-2*dis[ff];
				modify1(1,dfn[x],kk);
			}
		}else {
			int x;
			in(x);
			int res=0;
			int d=get1(1,x);
			res=d*siz[x];
			res+=Ans(1,dfn[x]+1,dfn[x]+siz[x]-1);
			printf("%lld\n",res);
		}
	}
}
fire main() {
	while(T--) {
		solve();
	}
	return false;
}
```
