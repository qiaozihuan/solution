# 思路
首先可以列出一个转移方程式，我们设 $f_i$ 表示 $i$ 走到 $1$ 的最短时间，那么 $f_i=\min(f_l+(dep_i-dep_l)\times v_i)$ 然后你发现这个东西是 $n^2$ 的，考虑优化，我们发现这个式子很符合一次函数，所以我们把它打开变成 $f_i=\min(f_i,f_l+dep_i\times v_i-dep_l\times v_i)$ 那么我们发现每次查询都是查询一条到根节点的路径上这个东西的最小值直接上可持久化李超线段树即可。
# 代码
细节见代码。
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
const int N=1e5+10,M=1e9+1;
vector<pair<int,int>>v[N];
int idx;
struct line{
	int k,b;
	int id;
};
int calc(int x,line g) {
	return g.k*x+g.b;
}
struct node{
	int l,r;
	line mx;
}tr[N*30];
int rt[N];
int modify(int u,int l,int r,line k) {
	int p=++idx;
	tr[p]=tr[u];
	if(!tr[p].mx.id) {
		tr[p].mx=k;
		return p;
	}
	int l1=calc(l,k),r1=calc(r,k);
	int l2=calc(l,tr[p].mx),r2=calc(r,tr[p].mx);
	if(l2>l1&&r2>r1) {
		tr[p].mx=k;
		return p;
	}
	else if(l2>l1||r2>r1) {
		int mid=l+r>>1;
		int mid1=calc(mid,k),mid2=calc(mid,tr[p].mx);
		if(mid1<mid2) swap(tr[p].mx,k);
//		cout<<l<<' '<<r<<' '<<k.id<<' '<<tr[u].mx.id<<endl;
		l1=calc(l,k),r1=calc(r,k);
		l2=calc(l,tr[p].mx),r2=calc(r,tr[p].mx);
		if(l1<l2) {
//			cout<<"fdafa\n";
			tr[p].l=modify(tr[u].l,l,mid,k);
		}
		if(r1<r2) tr[p].r=modify(tr[u].r,mid+1,r,k);
	}
	return p;
}
int Ans(int u,int l,int r,int x) {
	if(!tr[u].mx.id) return 1e18;
	int res=calc(x,tr[u].mx);
	if(l==r) return res;
	int mid=l+r>>1;
	if(mid>=x) res=min(res,Ans(tr[u].l,l,mid,x));
	else res=min(res,Ans(tr[u].r,mid+1,r,x));
	return res;
}
int dis[N],w[N],vv[N],f[N],n;
void dfs(int x,int fa) {
	if(x!=1) f[x]=Ans(rt[x],1,M,vv[x])+w[x]+dis[x]*vv[x];
	for(auto to:v[x]) {
		if(to.first==fa) continue;
		line c={-dis[x],f[x],x};
		rt[to.first]=modify(rt[x],1,M,c);
		dis[to.first]=dis[x]+to.second;
		dfs(to.first,x);
	}
}
int si;
void solve() {
	in(n),in(si);
	rep(i,1,n-1) {
		int x,y,z;
		in(x),in(y),in(z);
		v[x].pb({y,z});
		v[y].pb({x,z});
	}
	memset(f,0x3f,sizeof f);
	f[1]=false;
	rep(i,2,n) in(w[i]),in(vv[i]);
	dfs(1,0);
	rep(i,2,n)  printf("%lld ",f[i]);
}
fire main() {
	while(T--) {
		solve();
	}
	return false;
}
```
