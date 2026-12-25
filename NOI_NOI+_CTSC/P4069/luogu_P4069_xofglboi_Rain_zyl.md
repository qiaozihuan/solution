## 题目大意

在一棵带边权的树上，有 $m$ 次操作，每一次操作给定 $x$ 和 $y$，要么给定 $a$ 和 $b$，为 $x$ 和 $y$ 路径上的每个点 $z$ 增加一个 $a\times\operatorname{dis}(x,z)+b$。要么查询 $x$ 到 $y$ 路径上点包含的数的最小值。

## 题目分析

李超线段树板子题。

树链剖分加线段树等于[这道题](https://www.luogu.com.cn/problem/P3384)（蓝）。

树链剖分加可持久化线段树等于[这道题](https://www.luogu.com.cn/problem/P7671)（紫，但感觉比这题还难写）。

树链剖分加李超线段树等于现在的这一题，~~不知道为什么评黑。~~

- 对于添加操作

显然，树上距离肯定是要转换为深度，把路径分为 $x$ 到 $lca$ 和 $y$ 到 $lca$ 两段，这样就可以使得**操作添加的值只和被添加节点的深度有关**，而深度是可以深搜预处理出来的。

然后可以一眼发现添加的数是一个有关 $dep_x$ 的一次函数，可以用带标记永久化的李超线段树轻松维护。

李超线段树的复杂度为 $O(\log^2 n)$，树剖的复杂度为 $O(\log n)$，这一部分操作复杂度为 $O(\log^3 n)$。

- 对于查询操作

由于是要查询区间的最小值，我们在李超线段树的节点中增加一个量表示当前区间的最小值，不然走到底复杂度会爆炸。

其次，一次函数的最值肯定是在定义域的左右端点出现，所以查询时只用记录一下经过的线段树节点的左右端点的取值。

这一部分复杂度为 $O(\log^2 n)$。

总复杂度 $O(n\log^3 n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define int ll
#define L x<<1
#define R x<<1|1
#define mid (l+r>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define Root 1,1,n
#define OK l>=Ll&&r<=Rr
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define pb push_back
#define ull unsigned long long
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned int 
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57) s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =1e5+5,M=4e5+5,inf=2147000000;
const double eps=1e-6;
const ll mod=998244353,llf=123456789123456789;
using namespace std;
int n=read(),m=read(),h[N],to[N<<1],nxt[N<<1],w[N<<1],cnt,f[N],dep[N],siz[N],son[N],top[N],dfn[N],Time,Id[N];
inline void add(int a,int b,int c){
	to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt,w[cnt]=c;
} 
inline void dfs(int x,int fa){
	f[x]=fa,siz[x]=1;
	e(x)if(y^fa){
		dep[y]=dep[x]+w[i],dfs(y,x),siz[x]+=siz[y];
		if(siz[y]>siz[son[x]])son[x]=y;
	}
}
inline void Dfs(int x,int low){
	dfn[x]=++Time,Id[Time]=x,top[x]=low;
	if(son[x])Dfs(son[x],low);
	e(x)if(y^f[x]&&y^son[x])Dfs(y,y);
}
struct seg{
	int w,id;
}xd[N<<2];
struct segment{
	int k,b;
}s[N<<1];
int tot;
inline void create(int x,int y){
	s[++tot]={x,y};
}
inline int lca(int x,int y){
	while(top[x]^top[y])dep[top[x]]>dep[top[y]]?x=f[top[x]]:y=f[top[y]];
	return dep[x]<dep[y]?x:y;
}
inline void getup(int x){
	xd[x].w=min({xd[L].w,xd[R].w,xd[x].w});
}
inline int got(int x,int id){
	return dep[Id[x]]*s[id].k+s[id].b;
}
inline bool cmp(int a,int b){
	return a<b;
}
inline void solve(int x,int l,int r,int id){
	if(!xd[x].id)xd[x].id=id;
	if(cmp(got(mid,id),got(mid,xd[x].id)))swap(id,xd[x].id);
	xd[x].w=min({xd[x].w,got(l,xd[x].id),got(r,xd[x].id)});
	if(cmp(got(l,id),got(l,xd[x].id)))solve(lc,id);
	if(cmp(got(r,id),got(r,xd[x].id)))solve(rc,id);
	if(l^r)getup(x);//这里要注意，线段树叶子节点pushup很可能会出现bug，在平常写线段树不会注意到，但李超线段树的递归下传可能会达到叶子结点，所以要特判。
}
inline void build(int x,int l,int r){
	xd[x].w=llf;
	if(l==r)return;
	build(lc),build(rc);
}
inline void modify(int x,int l,int r,int Ll,int Rr,int id){
	if(OK){
		solve(x,l,r,id);
		return;
	}
	if(Rr<=mid)modify(lc,Ll,Rr,id);
	else if(Ll>mid)modify(rc,Ll,Rr,id);
	else modify(lc,Ll,Rr,id),modify(rc,Ll,Rr,id);
	getup(x);
}
inline int query(int x,int l,int r,int Ll,int Rr){
	if(OK)return xd[x].w;
	int now=llf;
	if(xd[x].id)now=min({now,got(max(l,Ll),xd[x].id),got(min(Rr,r),xd[x].id)});
	if(Rr>=l&&Ll<=mid)now=min(now,query(lc,Ll,Rr));
	if(Ll<=r&&Rr>mid)now=min(now,query(rc,Ll,Rr));
	return now;
}
inline void insert(int x,int y,int a,int b){
	int Lca=lca(x,y);
	create(-a,a*dep[x]+b),create(a,a*(dep[x]-2LL*dep[Lca])+b);
	while(top[x]^top[Lca]){
		modify(Root,dfn[top[x]],dfn[x],tot-1);
		x=f[top[x]];
	}
	modify(Root,dfn[Lca],dfn[x],tot-1);
	while(top[y]^top[Lca]){
		modify(Root,dfn[top[y]],dfn[y],tot);
		y=f[top[y]];
	}
	modify(Root,dfn[Lca],dfn[y],tot);
}
inline int quest(int x,int y){
	int ans=llf;
	while(top[x]^top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		ans=min(ans,query(Root,dfn[top[x]],dfn[x])),x=f[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	ans=min(ans,query(Root,dfn[x],dfn[y]));
	return ans;
}
signed main(){
	for(int i=1,x,y,z;i^n;i++)x=read(),y=read(),z=read(),add(x,y,z),add(y,x,z);
	dfs(1,0),Dfs(1,1),build(Root);
	for(int i=1,opt,x,y,a,b;i<=m;i++){
		opt=read();
		if(opt==1)x=read(),y=read(),a=read(),b=read(),insert(x,y,a,b);
		else x=read(),y=read(),pf(quest(x,y)),putchar('\n');
	}
	return 0;
}
```
