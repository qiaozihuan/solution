# 前言
感觉一步一步来还是挺简单的。
# 思路
我们发现这个数字可以想象成一个 $n$ 进制数，所以若 $x$ 更小那么这个数一定排在前面，而对于 $\operatorname{lca}(x,y)$ 也同理，首先我们可以通过计算算出 $x$ 的值，并求出其的新排名 $k$，然后我们发现既然固定了 $x$ 那么 $\operatorname{lca}(x,y)$ 一定在 $x\to rt$ 的路径上，考虑对于 $x$ 的一个祖先 $k$ 能贡献的个数为 $k$ 的子树中除了走向 $x$ 的那一棵，于是我们对于走到一个点 $x$ 可以将其祖先及其贡献全部塞入线段树中那么考虑找到最短的一个前缀使得 $1\sim x$ 的和 $\geq k$ 这个直接线段树上二分做到，那么我们就确定了 $x,lca$ 了，直接把询问挂在 $\operatorname{lca}$ 那里，就变成查询一棵子树中（扣掉一个儿子的子树）的第 $k$ 小值了，直接线段树合并维护即可，注意还要特判一下 $x=\operatorname{lca}$ 的情况。
# 代码
细节见代码，打得有点史。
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
#define fire signed
#define int long long
#define il inline
template<class T> il void print(T x) {
	if(x<0) printf("-"),x=-x;
	if (x > 9) print(x / 10);
	putchar(x % 10 + '0');
}
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    while (ch < '0' || ch > '9') {ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
}
int T=1;
const int N=1e5+10;
vector<int>v[N];
struct node{
	int l,r;
	int sum;
}tr[N<<6];
int idx,rt[N];
int n,q;
vector<pair<int,int>>qu[N];
void up(int x) {
	tr[x].sum=tr[tr[x].l].sum+tr[tr[x].r].sum;
}
void modify(int &u,int l,int r,int k) {
	if(!u) u=++idx;
	if(l==r) {
		tr[u].sum++;
		return;
	}
	int mid=l+r>>1;
	if(mid>=k) modify(tr[u].l,l,mid,k);
	else modify(tr[u].r,mid+1,r,k);
	up(u);
}
int merge(int x,int y,int l,int r) {
	if(!x||!y) return x+y;
	int p=++idx;
	tr[p]=tr[x];
	if(l==r) {
		tr[p].sum+=tr[y].sum;
		return p;
	}
	int mid=l+r>>1;
	tr[p].l=merge(tr[x].l,tr[y].l,l,mid);
	tr[p].r=merge(tr[x].r,tr[y].r,mid+1,r);
	up(p);
	return p;
}
int siz[N];
int f[N][20],dep[N];
int Ans(int u,int lst,int l,int r,int k) {
	if(l==r) return l;
	int mid=l+r>>1;
	if(tr[tr[u].l].sum-tr[tr[lst].l].sum>=k) return Ans(tr[u].l,tr[lst].l,l,mid,k);
	return Ans(tr[u].r,tr[lst].r,mid+1,r,k-(tr[tr[u].l].sum-tr[tr[lst].l].sum));
}
void dfs(int x,int fa) {
	modify(rt[x],1,n,x);
	dep[x]=dep[fa]+1;
	f[x][0]=fa;
	siz[x]=1;
	for(auto to:v[x]) {
		if(to==fa) continue;
		dfs(to,x);
		rt[x]=merge(rt[x],rt[to],1,n);
		siz[x]+=siz[to];
	}
}
struct qyy{
	int x,id,k;
};
vector<qyy>qy[N];
struct nn1{
	int l,r;
	int sum; 
}tt[N<<2];
void up1(int x) {
	tt[x].sum=tt[x<<1].sum+tt[x<<1|1].sum;
}
void build(int u,int l,int r) {
	tt[u]={l,r};
	if(l==r) return;
	int mid=l+r>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	up1(u);
}
void modify(int u,int x,int k)  {
	if(tt[u].l==tt[u].r) {
		tt[u].sum+=k;
		return;
	}
	int mid=tt[u].l+tt[u].r>>1;
	if(mid>=x) modify(u<<1,x,k);
	else modify(u<<1|1,x,k);
	up1(u);
}
int Ans(int u,int x) {
	if(!x) return false;
	if(tt[u].r==tt[u].l) return tt[u].sum;
	int mid=tt[u].l+tt[u].r>>1;
	if(mid>=x)  return Ans(u<<1,x);
	return Ans(u<<1|1,x)+tt[u<<1].sum;
}
int query(int x,int k) {
	if(tt[x].l==tt[x].r) return tt[x].l;
	if(tt[x<<1].sum>=k) return query(x<<1,k);
	return query(x<<1|1,k-tt[x<<1].sum);
}
void dfs1(int x,int fa) {
	for(auto to:v[x]) {
		if(to==fa) continue;
		modify(1,x,siz[x]-siz[to]);
		dfs1(to,x);
		modify(1,x,-siz[x]+siz[to]);
	}
	modify(1,x,siz[x]);
	for(auto to:qu[x]) {
		int l=1,r=n,res=query(1,to.first);
		qy[res].pb({x,to.second,to.first-Ans(1,res-1)});
	}
	modify(1,x,-siz[x]);
}
int ans[N];
void solve() {
	in(n),in(q);
	int rtt=0;
	rep(i,1,n) {
		int x;
		in(x);
		if(!x) {
			rtt=i;
			continue;
		}
		v[x].pb(i);
		v[i].pb(x);
	}
	dfs(rtt,0);
	rep(j,1,19) rep(i,1,n) f[i][j]=f[f[i][j-1]][j-1];
	build(1,1,n);
	rep(i,1,q) {
		int k;
		in(k);
		int tt=(k-1)/n;
		int x=tt+1;
		qu[x].pb({k-(tt*n),i});
	}
	dfs1(rtt,0); 
	rep(i,1,n) {
		for(auto to:qy[i]) {
			if(to.x!=i){
				int now=to.x;
				rep1(j,19,0) {
					if(dep[f[now][j]]>=dep[i]+1) {
						now=f[now][j];
					}
				}
				int y=Ans(rt[i],rt[now],1,n,to.k);
				ans[to.id]=(to.x-1)*n*n+(i-1)*n+y-1;
			}else {
				int y=Ans(rt[i],rt[0],1,n,to.k);
				ans[to.id]=(to.x-1)*n*n+(i-1)*n+y-1;
			}
		}
	}
	rep(i,1,q) printf("%lld\n",ans[i]);
}
fire main() {
	while(T--) {
		solve();
	}
	return false;
}
```
行稳致远。
