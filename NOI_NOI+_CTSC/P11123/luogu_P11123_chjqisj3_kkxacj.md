#### 前言

十分有趣的题，不过赛时一直在想把换根的 $n$ 优化掉，然后就似了。

#### 思路

首先要求最大值最小，我们先考虑二分把题目转化为一个判定性问题，然后会发现，我们直接从上到下的考虑，其实是很麻烦的。

我们从下往上考虑一个贪心，我们考虑所有 $dep_i>mid$ 的，每次从里面选一个深度最大的 $x$，然后删除 $x$ 的 $mid-1$ 级祖先的子树，知道所有还在的点的深度 $\le mid$，这样操作次数一定是最少的，我们考虑数据结构维护这一个过程，具体的就线段树维护每个点的深度，然后删子树就是区间减去 $\inf$，求 $k$ 级祖先就倍增求就好了，单次复杂度 $k\log^2$。

对于换根，其实是可以通过分讨解决求 $k$ 级祖先，然后每个点的深度也好搞，复杂度可以做到 $n\times k \times \log^2$。

具体的，在求 $x$ 在 $y$ 为根时的 $k$ 级祖先（假设一定有）的分讨如下：

我们先对于根为 $1$ 时跑一遍。

然后先求出 $x,y$ 在以 $1$ 为根的最近公共祖先 $z$。

1. 如果 $x$ 是 $y$ 祖先，那么就是 $y$ 跳 $dep_y-dep_x-k$ 次。

1. 如果 $dep_x-dep_z \ge k$，那么 $x$ 直接跳就好了。

1. 否则就是 $y$ 跳 $dep_x+dep_y-2\times dep_z-k$ 次。


继续观察，注意到对于两个相邻点，答案相差不超过 $1$，比如我们对于 $y$ 还是进行 $x$ 的构建方式，然后对于 $y$ 的子树深度减一了，肯定合法，对于 $x$ 那边的深度加一，我们给答案也加一，那对于它们来说还是在对于原来的 $x$ 这里看，所以也一定合法。

所以只需要判一下 $ans-1,ans,ans+1$ 即可，复杂度 $n\times k\times \log$。

**code**
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ls (p<<1)
#define rs ((p<<1)+1)
#define mid ((c[p].l+c[p].r)>>1)
#define getchar() (p1 == p2 && (p2 = (p1 = buf1) + fread(buf1, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
char buf1[1 << 23], *p1 = buf1, *p2 = buf1, ubuf[1 << 23], *u = ubuf;
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],to,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++to]=48+x%10;while(to) pc(stk[to--]);}
}
using namespace IO;
const int N = 2e5+10,inf = 1e7;
int T1,T,x,y,n,k,t,head[N],ans[N],cnt,dep[N],f[N][20],lg[N],op;
int dfn[N],siz[N],son[N],col[N],id[N],fa[N],cnt1;
struct w
{
	int to,nxt;
}b[N<<1];
int cnt2;
struct w2
{
	int l,r,z;
}A[N<<1];
struct w1
{
	int l,r,mx,ad;
}c[N<<2],d[N<<2];
inline void add(int x,int y)
{
	b[++cnt].nxt = head[x];
	b[cnt].to = y;
	head[x] = cnt;
}
void dfs(int x,int y)
{
	siz[x] = 1; fa[x] = f[x][0] = y;
	for(int i = 1;i <= lg[dep[x]];i++) f[x][i] = f[f[x][i-1]][i-1];
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
		{
			dep[b[i].to] = dep[x]+1,dfs(b[i].to,x);
			siz[x] += siz[b[i].to];
			if(siz[son[x]] < siz[b[i].to]) son[x] = b[i].to; 
		}
}
void dfs1(int x,int y,int z)
{
	col[x] = z,dfn[x] = ++cnt1,id[cnt1] = x;
	if(!son[x]) return;
	dfs1(son[x],x,z);
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y && b[i].to != son[x])
			dfs1(b[i].to,x,b[i].to);
}
void build(int p,int l,int r)
{
	c[p].l = l,c[p].r = r,c[p].ad = 0;
	if(l == r)
	{
		c[p].mx = dep[id[l]];
		return;
	}
	build(ls,l,mid),build(rs,mid+1,r);
	c[p].mx = max(c[ls].mx,c[rs].mx);
}
void change(int p,int l,int r,int k)
{
	if(l <= c[p].l && c[p].r <= r)
	{
		c[p].mx += k; c[p].ad += k;
		return;
	}
	if(l <= mid) change(ls,l,r,k);
	if(mid < r) change(rs,l,r,k);
	c[p].mx = max(c[ls].mx,c[rs].mx)+c[p].ad;
}
int op1,op2,l,r,Mid;
int query(int p,int x=0)
{
	if(c[p].l == c[p].r) return c[p].l;
	x += c[p].ad;
	if(c[ls].mx > c[rs].mx) return query(ls,x);
	else return query(rs,x);
}
inline int lca(int x,int y)
{
	if(dep[x] < dep[y]) swap(x,y);
	while(dep[x] != dep[y]) x = f[x][lg[dep[x]-dep[y]]];
	if(x == y) return x;
	for(int i = lg[dep[x]];i >= 0;i--)
		if(f[x][i] != f[y][i]) x = f[x][i],y = f[y][i];
	return f[x][0];
} 
inline int Lca(int x,int y,int z)
{
	if(dfn[x] <= dfn[z] && dfn[z] <= dfn[x]+siz[x]-1)
	{
		y = (dep[z]-dep[x]-y); x = z;
		for(int i = lg[dep[x]];i >= 0;i--)
			if((y&(1<<i))) x = f[x][i];
		return x;
	}
	int o = lca(x,z);
	if(dep[x]-dep[o] >= y)
	{
		for(int i = lg[dep[x]];i >= 0;i--)
			if((y&(1<<i))) x = f[x][i];
		return x;
	}
	y = (dep[z]-dep[o]+dep[x]-dep[o]-y); x = z;
	for(int i = lg[dep[x]];i >= 0;i--)
		if((y&(1<<i))) x = f[x][i];
	return x;
} 
int qw;
void dfs2(int x,int y)
{
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
		{ qw = 0;
			change(1,dfn[b[i].to],dfn[b[i].to]+siz[b[i].to]-1,-2),change(1,1,n,1);
			for(int z = max(1,ans[x]-1);z <= ans[x];z++)
			{
				op = 0; Mid = z; cnt2 = 0; 
				for(int j = 1;j <= k;j++)
				{ 
					if(c[1].mx <= Mid) { op = 1; break; }
					op1 = id[query(1)];
		 			op1 = Lca(op1,Mid-1,b[i].to);
					if(dfn[op1] <= dfn[b[i].to] && dfn[b[i].to] <= dfn[op1]+siz[op1]-1)
					{
						op2 = Lca(op1,1,b[i].to);
						A[++cnt2].l = 1,A[cnt2].r = n,A[cnt2].z = -inf;
						change(1,1,n,-inf);
						A[++cnt2].l = dfn[op2],A[cnt2].r = dfn[op2]+siz[op2]-1,A[cnt2].z = inf;
						change(1,dfn[op2],dfn[op2]+siz[op2]-1,inf);
					}
					else
					{
						A[++cnt2].l = dfn[op1],A[cnt2].r = dfn[op1]+siz[op1]-1,A[cnt2].z = -inf;
						change(1,dfn[op1],dfn[op1]+siz[op1]-1,-inf);
					}
				}
				if(c[1].mx <= Mid) op = 1;
				for(int i = 1;i <= cnt2;i++) change(1,A[i].l,A[i].r,-A[i].z);
				if(op == 1)
				{
					ans[b[i].to] = Mid,dfs2(b[i].to,x); qw = 1;
					change(1,dfn[b[i].to],dfn[b[i].to]+siz[b[i].to]-1,2),change(1,1,n,-1);
					break;
				}
			}
			if(!qw)
			{
				ans[b[i].to] = ans[x]+1,dfs2(b[i].to,x);
				change(1,dfn[b[i].to],dfn[b[i].to]+siz[b[i].to]-1,2),change(1,1,n,-1);
			}
		}
}
signed main()
{
	read(n),read(k),read(t); cnt = cnt1 = 0; 
	for(int i = 1;i <= n;i++) head[i] = son[i] = 0;
	for(int i = 2;i <= n;i++) lg[i] = lg[i/2]+1;
	for(int i = 1;i <= n;i++)
		for(int j = 0;j <= lg[n];j++)
			f[i][j] = 0;
	for(int i = 1;i < n;i++) read(x),read(y),add(x,y),add(y,x);
	l = 1,r = n; dfs(1,0); dfs1(1,0,1); build(1,1,n);
	while(l <= r)
	{
		Mid = ((l+r)>>1); op = 0; cnt2 = 0;
		for(int i = 1;i <= k;i++)
		{
			if(c[1].mx <= Mid) { op = 1; break; }
			op1 = id[query(1)];
			op1 = Lca(op1,Mid-1,1); 
			change(1,dfn[op1],dfn[op1]+siz[op1]-1,-inf);
			A[++cnt2].l = dfn[op1],A[cnt2].r = dfn[op1]+siz[op1]-1,A[cnt2].z = -inf;
		}  if(c[1].mx <= Mid) op = 1;
		for(int i = 1;i <= cnt2;i++) change(1,A[i].l,A[i].r,-A[i].z);
		if(op) r = Mid-1,ans[1] = Mid;
		else l = Mid+1;
	}
	if(t == 0) { print(ans[1]),pc('\n'); }
	else { dfs2(1,0); for(int i = 1;i <= n;i++) print(ans[i]),pc(' '); pc('\n'); }
	flush();
	return 0;
}
```
