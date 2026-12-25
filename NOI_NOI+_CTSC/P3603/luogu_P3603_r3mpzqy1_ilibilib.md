## 分析

树上在线询问，莫队不了一点，

可以通过维护一个 bitset 求个数和 mex。



因为 点权 $\le30000$，不需要离散化。

处理路径上每个点，将 bitset 的点权位设为 $1$。

最后 `count()` 就能得出有多少种不同的点权。

mex 就是要寻找第一个没出现的数，即 bitset 中第一个 $0$。

那我们可以将维护的 bitset 取反，然后 `_Find_first()` 即可。



至于优化时间，我们可以在树上找几个点设为关键点，

然后预处理这个关键点向上到另一个关键点的 bitset，

这样查询的时候就可以更快地跳了。



## code

```cpp
#include<bits/stdc++.h>
#define sc scanf
#define pt printf
#define gc getchar
#define pc putchar
#define N 100010
using namespace std;
template<typename T>
inline void read(T &x)
{
	x=0;char c=gc();
	while(c<'0'||c>'9') c=gc();
	while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+c-48,c=gc();
}
template<typename T>
inline void write(T x)
{
	if(x>9) write(x/10);
	pc(x%10^48);
}
struct qxx{int nx,to;}tu[N<<1];int hd[N];
int sz[N],son[N],dp[N],tp[N],fa[N],a[N],b[N];
int lim=2000,fk=1;//设置一个限制，深度差超过限制则新增关键点
int pos[N],bg[N],nx[N],bs=0,p[N];
bitset<30010>cnt[20010];
bitset<30010>nw;
bool bl[N];
void dfs1(int u)
{
	if(!bg[fk]) pos[u]=fk,bg[fk]=u,bl[u]=true;//求关键点
	dp[u]=dp[fa[u]]+1;sz[u]=1;
	if(dp[u]-dp[bg[fk]]>=lim) pos[fk]=u,++fk;
	for(int i=hd[u];i;i=tu[i].nx)
	{
		int v=tu[i].to;
		if(v^fa[u])
		{
			fa[v]=u;dfs1(v);
			sz[u]+=sz[v];
			son[u]=sz[v]>sz[son[u]]?v:son[u];
		}
	}
	if(bg[fk]==u) pos[u]=fk,++fk;
}
void dfs2(int u,int top)
{
	tp[u]=top;
	if(son[u]) dfs2(son[u],top);
	for(int i=hd[u];i;i=tu[i].nx)
	{
		int v=tu[i].to;
		if(v^fa[u]&&v^son[u]) dfs2(v,v);
	}
}
int lca(int x,int y)
{
	while(tp[x]^tp[y]) dp[tp[x]]>dp[tp[y]]?x=fa[tp[x]]:y=fa[tp[y]];
	return dp[x]<dp[y]?x:y;
}
int main()
{
	int n,x,y,z,q,ans,m,last=0,bs=0;
	bool f;
	char op;
	read(n);read(q);read(f);
	for(int i=1;i<=n;++i) read(a[i]);
	for(int i=1;i<n;++i)
	{
		read(x),read(y);
		tu[i]={hd[x],y};hd[x]=i;
		tu[n+i]={hd[y],x};hd[y]=n+i;
	}
	dfs1(n/2);
	dfs2(n/2,n/2);
	for(int i=2;i<fk;++i)
	{
		int v=bg[i];
		do
		{
			cnt[i].set(a[v]);
			v=fa[v];
		}
		while(!bl[v]);
		nx[i]=pos[v];
	}//预处理关键点向上到另一个关键点的bitset
	for(int i=1;i<=q;++i)
	{
		nw.reset();
		read(z);
		while(z--)
		{
			read(x),read(y);
			if(f) x^=last,y^=last;
			m=lca(x,y);
			while(x^m)
			{
				if(bl[x]&&dp[bg[nx[pos[x]]]]>=dp[m]) nw|=cnt[pos[x]],x=bg[nx[pos[x]]];//加速跳
				else
				{
					nw.set(a[x]);	
					x=fa[x];
				}
			}
			while(y^m)
			{
				if(bl[y]&&dp[bg[nx[pos[y]]]]>=dp[m]) nw|=cnt[pos[y]],y=bg[nx[pos[y]]];
				else
				{
					nw.set(a[y]);
					y=fa[y];
				}
			}
			nw.set(a[m]);
		}
		x=nw.count(),y=(~nw)._Find_first();
		last=x+y;
		write(x);pc(' ');write(y);pc('\n');
	}
}
```
