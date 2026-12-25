考虑求出每个点作为最终答案的概率。

设当前考虑的点权值为 $x$，我们将 $\le x$ 的叶子权值改为 $0$，$>x$ 的权值改为 $1$，然后可以通过简单的树形 DP 求出根节点为 $0$，也就是权值 $\le x$ 的概率。全部求出来之后做一次差分即可得到每个点的权值。

将叶子按照权值从小到大排序，每次只需要将一个叶子权值从 $0$ 改成 $1$，并查询 DP 值，动态 DP 维护即可。复杂度 $O(n\log n)$。注意本题无需矩阵，可以直接维护一次函数。

[动态 DP](/problem/P4719)

[动态 DP 加强版](/problem/P4751)

[我使用的全局平衡二叉树实现](https://return20071007.blog.uoj.ac/blog/8981)

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int Spp{1<<20};
char buf[Spp],*p1,*p2;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,Spp,stdin),p1==p2)?EOF:*p1++)
template <typename T>
void read(T &x) {
	char c;int f{1};
	do x=(c=getchar())^48;
	while (!isdigit(c)&&c!='-');
	if (x==29) f=-1,x=0;
	while (isdigit(c=getchar()))
		x=(x<<3)+(x<<1)+(c^48);
	x*=f;
}
template <typename T,typename ...Args>
void read(T& x,Args&... args) {read(x);read(args...);}
using u32=unsigned;
using u64=unsigned long long;
constexpr u32 N(3e5),b6e0{998244353};
struct matrix {
	u64 x,y;
	matrix(u64 a=1,u64 b=0):x{a},y{b} {}
	friend matrix operator+(matrix a,matrix b) {
		return {a.x*b.x%b6e0,(a.y*b.x+b.y)%b6e0};
	}
} tr[N+5],p[N+5];
int tf[N+5],lb[N+5],fa[N+5],d[N+5];
int son[N+5],sz[N+5];
int st[N+5],tp,sum[N+5];
u32 a[N+5];
vector<int> e[N+5];
matrix mv(matrix t,int u) {
	return {((a[u]-1)*(b6e0+t.y-1)+t.y*a[u])%b6e0,t.y*(b6e0+1-a[u])%b6e0};
}
void pushup(int x) {
	tr[x]=p[x];
	for (int y{fa[x]};tf[y]==x;y=lb[y]) tr[x]=tr[x]+tr[y];
}
void init(int u) {
	d[u]=d[fa[u]]+1;
	sz[u]=1;
	for (auto v:e[u]) {
		init(v);
		sz[u]+=sz[v];
		if (sz[v]>sz[son[u]]) son[u]=v;
	}
}
int build(int l,int r) {
	int u{st[r--]};
	lb[u]=st[l-1];
	if (l<=r) {
		int p{upper_bound(sum+l,sum+r+1,sum[l-1]+sum[r]>>1)-sum};
		tf[build(l,p)]=u;
		if (p<r) tf[build(p+1,r)]=u;
	}
	pushup(u);
	return u;
}
int rt;
void hld(int u,int top) {
	st[++tp]=u;sum[tp]=sum[tp-1]+sz[u];
	if (son[u]) {
		sum[tp]-=sz[son[u]];
		for (auto v:e[u])
			if (v!=fa[u]&&v!=son[u]) hld(v,v);
		hld(son[u],top);
	} else {
		p[u]={0,0};
		build(tp-d[u]+d[top],tp);
		if (top==1) rt=u;
		p[lb[u]]=mv(tr[u],lb[u]);
	}
	--tp;
}
void modify(int u) {
	p[u]={0,1};
	while (u) {
		pushup(u);
		if (!tf[u]) p[lb[u]]=mv(tr[u],lb[u]),u=lb[u];
		else u=tf[u];
	}
}
int c[N+5];
signed main() {
	int n;read(n);
	for (int i{1};i<=n;++i) {
		read(fa[i]);
		e[fa[i]].push_back(i);
	}
	for (int i{1};i<=n;++i) {
		read(a[i]);
		if (e[i].size()) a[i]=a[i]*796898467uLL%b6e0; // 1e4 * 796898467 = 1
	}
	init(1);hld(1,1);
	iota(c+1,c+1+n,1);
	sort(c+1,c+1+n,[](int x,int y){return a[x]<a[y];});
	u64 ans{0},lst{0},tot{0};
	for (int i{1};i<=n;++i) {
		int u{c[i]};
		if (e[u].size()) continue;
		++tot;
		modify(u);
		u64 pro{(tr[rt].y+b6e0-lst)%b6e0};
		lst=tr[rt].y;
		ans=(ans+pro*pro%b6e0*a[u]%b6e0*tot)%b6e0;
	}
	cout<<ans<<endl;
	return 0;
}
```
