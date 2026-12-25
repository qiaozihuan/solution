## 题目大意

定义一颗有 $2m$ 颗叶子的树的权值如下：

- 叶子间两两匹配，匹配叶子之间的路径需覆盖所有边，匹配叶子之间距离和的最小值。

现在给你一棵初始的树。有若干次独立的询问，每次给出几个新点，与原树上的点连边，并询问新树的权值，如果叶子数不是偶数，输出 $-1$。

## 题目分析

以下都把树当成有根树。

首先考虑如果快速求一棵树的权值，这里可以将路径长度之和做一个简单的转换：

- 初始时每个叶子上都有个标记，你可以花费 $1$ 的代价使一个标记跳到父亲上，或者不花费代价使得两个标记在对应叶子的 $lca$ 处销毁，要求每条边都被跳过，且所有标记都被销毁，最终花费的代价。

然后，我们从简单的情况入手：对于儿子节点都是叶子的非根节点 $x$，如何决策？首先那些标记肯定得先跳到 $x$。

1. 如果只有 $1$ 个儿子，则肯定需要跳一步。

2. 如果有 $2$ 个儿子，由于 $x$ 连向父亲的边需要被跳，所以它们的标记不能在 $x$ 处销毁，之后准备跳到父亲上和其它子树的标记一起销毁。

3. 如果有 $3$ 个以上的儿子，我们可以尽量在 $x$ 处多销毁标记，但暂时还不知道如果保留标记过少会不会影响之后的决策，只知道如果保留 $1/2$ 个标记一定是局部最优的。

然后这时候会发现，对于一般的非根节点，它的儿子上保留的标记是能控制在 $1/2$ 个的，这时候就很容易得出一个结论：剔除需要留着跳父亲的 $1/2$ 个节点后，剩下的每个儿子上保留的标记数量不超过总数的一半，这使得它们之间可以两两匹配，且这样做是局部最优的。对根节点进行简单的讨论后发现最终所有的标记都会在根节点处完全销毁。然后就可以归纳证明，这样做是全局最优的。

这时候代价就很好计算，考虑每个点上会有多少标记会跳父亲，这只和子树内的叶子数的奇偶性有关，询问相当于给一些点接了叶子，使得到根的路径上的点子树内叶子数的奇偶性翻转，直接树剖线段树维护即可，复杂度 $O(n\log^2n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L x<<1
#define R x<<1|1
#define mid (l+r>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define OK Ll<=l&&r<=Rr
#define Root 1,1,n
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(int x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
using namespace std;
const int N=1e5+5;
const ll llf=1e18;
int n,m,deg[N],ct,a[N],pct,h[N],nxt[N<<1],to[N<<1],cnt;
inline void add_(int a,int b){
	to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt,deg[a]++;
}
int siz[N],son[N],f[N],top[N],sz[N];
inline void dfs(int x,int fa){
	f[x]=fa,siz[x]=1,sz[x]=deg[x]==1;
	e(x)if(y^fa)dfs(y,x),siz[x]+=siz[y],sz[x]+=sz[y],son[x]=siz[y]>siz[son[x]]?y:son[x];
}
int dfn[N],Time,Id[N];
bool v[N];
inline void Dfs(int x,int low){
	top[x]=low,dfn[x]=++Time,Id[Time]=x;
	if(son[x])Dfs(son[x],low);
	e(x)if(y^f[x]&&y^son[x])Dfs(y,y);
}
struct seg{
	int c1,c2;
	bool laz;
}xd[N<<2];
inline void getup(int x){
	xd[x]={xd[L].c1+xd[R].c1,xd[L].c2+xd[R].c2,xd[x].laz};
}
inline void rev(int x){
	swap(xd[x].c1,xd[x].c2),xd[x].laz^=1;
}
inline void pushdown(int x){
	if(xd[x].laz)rev(L),rev(R),xd[x].laz=0;
}
inline void build(int x,int l,int r){
	if(l==r){
		if(l^1)sz[Id[l]]%2==1?xd[x].c1=1:xd[x].c2=1;
		return;
	}
	build(lc),build(rc),getup(x);
}
inline void modify(int x,int l,int r,int Ll,int Rr){
	if(OK)return rev(x),void();
	pushdown(x);
	if(Ll<=mid)modify(lc,Ll,Rr);
	if(Rr>mid)modify(rc,Ll,Rr);
	getup(x);
}
inline void solve(int x){
	while(x)modify(Root,dfn[top[x]],dfn[x]),x=f[top[x]];
}
inline void Main(){
	n=read(),m=read();
	rep(i,2,n){
		int x=read(),y=read();
		add_(x,y),add_(y,x);
	}
	repn(i)ct+=deg[i]==1;
	dfs(1,0),Dfs(1,1),build(Root);
	pct=ct;
	while(m--){
		int d=read();
		rep(i,1,d){
			a[i]=read(),ct++;
			if(deg[a[i]]==1)ct--;
			v[i]=deg[a[i]]==1;
			deg[a[i]]++;
			if(!v[i])solve(a[i]);
		}
		if(ct&1)puts("-1");
		else cout <<xd[1].c1+xd[1].c2*2+d<<'\n';
		rep(i,1,d){
			deg[a[i]]--;
			if(!v[i])solve(a[i]);
		}
		ct=pct;
	}
}
signed main(){
	int T=1;
	while(T--)Main();
	return 0;
}	


```
