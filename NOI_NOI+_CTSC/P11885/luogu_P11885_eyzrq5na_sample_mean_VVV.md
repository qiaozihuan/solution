非常巧妙的 $O(n\log^2n)$ 做法。

注意到特殊性质：对于 $i<j$，要么 $v_i\le j$，要么 $v_j\le v_i$。假如我们把 $[i,v_i]$ 看作区间，那么区间彼此是不会出现部分重合的情况的。

然后有一种巧妙的建树方式，我们设 0 号点为树的根，对于 $u$，如果 $v_u\ne u+1$，我们就将 $u+1$ 作为 $u$ 的第一个儿子，即最左的儿子。对于 $v_u$，我们设其为 $u$ 子树外的下一个点，即 $dfn_{v_u}=dfn_u+sz_u$。

那么我们发现 $u\to v$ 的距离（注意这里的 $v$ 指的是点）就是 $u\to lca$ 路径上每个点的右兄弟个数加上 $lca\to v$ 路径上每个点的左兄弟个数加上点的个数，发现在 $lca$ 的儿子这一层恰好把 $lca$ 的儿子都多算了，减去即可。设 $a_u$ 为从根到 $u$ 每个点的右兄弟个数之和，$b_u$ 为从根到 $u$ 每个点的左兄弟个数再加上自身之和，$c_u$ 为从根到 $u$ 每个点的儿子个数之和，就有 $dis_{u,v}=a_u+b_v-c_{lca}$，画图理解一下（图丑请骂轻点）：

![](https://cdn.luogu.com.cn/upload/image_hosting/d2is5s2a.png)

红点加紫点就是 $a_3$，蓝点加紫点就是 $b_8$，然后我们发现实际上 1 号点和 9 号点都不需要走到，而 6 号点多走了一次，也就是算重的部分，恰好就是 0 号点的儿子个数。

为什么这是正确的？感性理解，$u$ 往上跳所遇到的第一个右兄弟就是 $v_u$，我们可以一直跳 $v_u$ 直到到达 $v$ 所在的子树的根（注意 $v$ 是点），发现是肯定可以到达的，因为每棵子树可以理解为 $[u,v_u)$ 的区间，跳到下一棵子树就是t跳到 $v_u$。然后通过跳 $u+1$ 和 $v_u$ 到达点 $v$。

发现这东西可以 dsu on tree，我们遍历完重子树之后先从右往左加入并处理重子树右边的轻子树，然后加入重子树的贡献以后再加入并处理从右往左的的重子树左边的轻子树，这一部分可以用两个树状数组。然后发现还没有统计到轻子树对重子树的贡献，可以遍历重子树的时候再用另一个树状数组维护。一些细节详见代码（虽然写得很丑）。

最好用 `vector` 存图，写起来简洁一点。

```
//Just Sayori
#pragma GCC diagnostic ignored "-Wnarrowing"
#pragma GCC diagnostic ignored "-Wsign-compare"
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <bitset>
#include <vector>
#include <random>
#include <climits>
#define ll long long
#define ull unsigned long long
#define lll __int128_t
#define rnt register int
#define gr getchar_unlocked
#define pr putchar_unlocked
#define N 500005
#define M 1000000007
using namespace std;
inline int read()
{
	int x=0,f=1;
	char ch=gr();
	while (ch<'0' || ch>'9') ch=='-'?f=-1,ch=gr():ch=gr();
	while (ch>='0' && ch<='9') x=(x<<3)+(x<<1)+(ch^48),ch=gr();
	return x*f;
}
inline void write(int x)
{
	uint8_t stack[39],*top=stack+39;
	if (x<0) pr('-'),x=-x;
	do *(--top)=x%10^48,x/=10;
	while (x);
	fputs((char*)top,stdout);
}
struct edge
{
	int v,next;
}e[N];
int n,m,cnt,top;
int a[N],b[N],c[N],v[N],sz[N],ans[N],dfn[N],pos[N],son[N],bson[N],head[N],stack[N];
inline void add(int u,int v)
{
	e[++cnt]={v,head[u]},head[u]=cnt,son[u]++;
}
struct BIT
{
	int tree[N];
	inline void modify(int u,int w)
	{
		if ((++u)<=0) return;
		for (;u<=n+1;u+=u&-u) tree[u]+=w;
	}
	inline int query(int u,int ans=0)
	{
		if ((++u)<=0) return 0;
		for (;u;u-=u&-u) ans+=tree[u];
		return ans;
	}
	inline void get1(int u,int w)
	{
		modify(b[u],w);
	}
	inline void get2(int u,int f,int w)
	{
		modify(min(m-b[u]+c[f],n),w);
	}
}t1,t2,t3;
void dfs1(int u)
{
	sz[u]=1,dfn[u]=++cnt,pos[cnt]=u;
	for (rnt i=head[u],num=0;i;i=e[i].next,num++)//注意链式前向星访问儿子是从右到左的
	{
		int v=e[i].v;
		a[v]=a[u]+num,b[v]=b[u]+son[u]-num,c[v]=c[u]+son[v];
		dfs1(v),sz[u]+=sz[v];
		if (!bson[u] || sz[v]>sz[bson[u]]) bson[u]=v;//注意这里的细节（特判 0）
	}
}
void dfs2(int u,bool k,int p=0)
{
	for (rnt i=head[u];i;i=e[i].next)
	{
		int v=e[i].v;
		if (v==bson[u]) continue;
		dfs2(v,0);
	}
	if (bson[u])
	{
		for (rnt i=head[u];i;i=e[i].next)
		{
			int v=e[i].v;
			if (v==bson[u]) break;
			for (rnt i=dfn[v];i<dfn[v]+sz[v];i++) t3.get2(pos[i],u,1);
		}
		dfs2(bson[u],1);
		for (rnt i=head[u];i;i=e[i].next)
		{
			int v=e[i].v;
			if (v==bson[u]) break;
			for (rnt i=dfn[v];i<dfn[v]+sz[v];i++) t3.get2(pos[i],u,-1);
		}
	}
	for (rnt i=head[u];i;i=e[i].next)
	{
		int v=e[i].v;
		if (v==bson[u])
		{
			p=i;break;
		}
		for (rnt i=dfn[v];i<dfn[v]+sz[v];i++) ans[pos[i]]+=t2.query(min(m-a[pos[i]]+c[u],n));
		for (rnt i=dfn[v];i<dfn[v]+sz[v];i++) t2.get1(pos[i],1);
	}
	for (rnt i=head[u];i;i=e[i].next)
	{
		int v=e[i].v;
		if (v==bson[u]) break;
		for (rnt i=dfn[v];i<dfn[v]+sz[v];i++) t2.get1(pos[i],-1),t1.get1(pos[i],1);
	}
	for (rnt i=p;i;i=e[i].next)
	{
		int v=e[i].v;
		if (v==bson[u]) continue;
		for (rnt i=dfn[v];i<dfn[v]+sz[v];i++) ans[pos[i]]+=t1.query(min(m-a[pos[i]]+c[u],n));
		for (rnt i=dfn[v];i<dfn[v]+sz[v];i++) t1.get1(pos[i],1);
	}
	ans[u]+=t1.query(min(m+b[u],n));
	ans[u]+=t3.query(n)-t3.query(a[u]-1);
	if (u) t1.get1(u,1);
	if (!k)
		for (rnt i=dfn[u];i<dfn[u]+sz[u];i++)
			t1.get1(pos[i],-1);
}
int main()
{
	n=read(),m=read(),v[n]=n+1,v[0]=n+2;
	for (rnt i=1;i<n;i++) v[i]=read();
	for (rnt i=1;i<=n;i++)
	{
		while (top && v[stack[top]]<v[i]) top--;
		add(stack[top],i),stack[++top]=i;\
	}
	cnt=0,c[0]=son[0],dfs1(0),dfs2(0,1);
	for (rnt i=1;i<=n;i++) write(ans[i]+1),pr(32);
	return 0;
}
```
### 感谢您的观看！
