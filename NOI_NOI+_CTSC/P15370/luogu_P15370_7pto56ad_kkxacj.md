#### 思路

钦定 $1$ 为根，考虑套路的二分解决第 $k$ 小，也就是二分看标记点为 $mid$ 是否可行。

然后画一下容易发现分为两种情况：

1. 前 $mid$ 个点没有经过 `lca`，即 $u$ 和 $v$ 的最近公共祖先，那么就是看第 $mid$ 个点的子树内的点 $l \le i \le r$ 的个数，直接把树拍成序列，然后上可持久化线段树区间查即可，也就是考虑前 $r$ 个点的减去考虑前 $l-1$ 个点的。
2. 考虑第 $mid+1$ 个点，直接用 $r-l+1$ 减去这个点子树内的满足 $l \le i \le r$ 的个数即可。

然后就没了，轻微卡常注意您的实现。

**code**
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],top,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++top]=48+x%10;while(top) pc(stk[top--]);}
}
using namespace IO;
const int N = 2e5+10;
int n,q,l,r,u,v,k,x,y,z,ans,head[N],cnt,root[N],o,o1;
int siz[N],dep[N],cnt1,dfn[N],id[N],lg[N],fa[N][20];
int L,R,Mid;
struct w
{
	int l,r,dat;
}a[N*30];
struct w1
{
	int to,nxt;
}b[N<<1];
inline void add(int x,int y)
{
	b[++cnt].nxt = head[x];
	b[cnt].to = y;
	head[x] = cnt;
}
void dfs(int x,int y)
{
	dfn[x] = ++cnt1,siz[x] = 1; dep[x] = dep[y]+1; fa[x][0] = y;
	for(int i = 1;i <= lg[dep[x]];i++)
		fa[x][i] = fa[fa[x][i-1]][i-1];
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
			dfs(b[i].to,x),siz[x] += siz[b[i].to];
}
int Lca(int x,int y)
{
	if(dep[x] < dep[y]) swap(x,y);
	while(dep[x] != dep[y]) x = fa[x][lg[dep[x]-dep[y]]];
	if(x == y) return x;
	for(int i = lg[dep[x]];i >= 0;i--)
		if(fa[x][i] != fa[y][i])
			x = fa[x][i],y = fa[y][i];
	return fa[x][0];
}
int Go(int x,int y)//x向上y步 
{
	for(int i = lg[dep[x]];i >= 0;i--)
		if(((1<<i)&y)) x = fa[x][i];
	return x;
}
int change(int p,int l,int r,int z)
{
	a[++cnt] = a[p]; p = cnt; a[p].dat++;
	if(l == r) return p;
	int mid = (l+r)/2;
	if(z <= mid) a[p].l = change(a[p].l,l,mid,z);
	else a[p].r = change(a[p].r,mid+1,r,z);
	return p;
}
int query(int p,int l,int r,int L,int R)
{
	if(L <= l && r <= R) return a[p].dat;
	int mid = (l+r)/2;
	if(L <= mid && mid < R) return query(a[p].l,l,mid,L,R)+query(a[p].r,mid+1,r,L,R);
	if(L <= mid) return query(a[p].l,l,mid,L,R);
	return query(a[p].r,mid+1,r,L,R);
}
signed main()
{
	read(n),read(q);
	for(int i = 1;i < n;i++) read(x),read(y),add(x,y),add(y,x);
	for(int i = 2;i <= n;i++) lg[i] = lg[i/2]+1;
	dfs(1,0); cnt = 0;
	for(int i = 1;i <= n;i++) root[i] = change(root[i-1],1,n,dfn[i]);//仅考虑前i个的 
	while(q--)
	{
		read(l),read(r),read(u),read(v),read(k);
		l = l^ans; r = r^ans; u = u^ans; v = v^ans; k = k^ans; x = Lca(u,v);//求出lca
		L = 1,R = dep[u]+dep[v]-2*dep[x]; ans = v;//保证有解
		int dw = dep[u]+dep[v]-2*dep[x]+1;
		while(L <= R)
		{
			Mid = ((L+R)>>1);
			if(Mid < dep[u]-dep[x]+1)//还没到lca 
			{
				y = Go(u,Mid-1);//到哪里了 
				o1 = query(root[r],1,n,dfn[y],dfn[y]+siz[y]-1)-query(root[l-1],1,n,dfn[y],dfn[y]+siz[y]-1);
				if(o1 >= k) ans = y,R = Mid-1;
				else L = Mid+1;//不够 
			}
			else
			{
				y = Go(v,dw-Mid-1);
				o1 = r-l+1-(query(root[r],1,n,dfn[y],dfn[y]+siz[y]-1)-query(root[l-1],1,n,dfn[y],dfn[y]+siz[y]-1));
				if(o1 >= k) ans = Go(y,1),R = Mid-1;
				else L = Mid+1;//不够 
			}
		}
		print(ans),pc('\n');
	} flush();
	return 0;
}
```
