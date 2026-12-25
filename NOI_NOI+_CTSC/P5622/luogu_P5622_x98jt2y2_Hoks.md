## 前言
LCT 题单里的，刚好我的[总结文章](https://www.luogu.com.cn/blog/Hok/cute-tree-decomposition)里把这题当做了练习题，就写篇题解吧。

写挂了没多久，挂的原因是我转换输入的函数没写返回值。
## 题意分析
题意简述：

> 1.$x,y$ 间连边。
> 
> 2.单点修改权值。
> 
> 3.求 $x\rightarrow y$ 上的割点权值和。

前两个操作都很好理解，重点在第三种操作上。

第三种操作的主要难点就在于如何动态求割点了。

首先我们考虑下之前静态求割点是怎么做的。

考虑建一颗圆方树，然后在圆方树上维护即可。

那怎么动态呢？

其实很简单，我们只需要在连边前，判断这两个点是否连通，如果已经连通了，那连上这条边就会产生一个环，也就是点双，给路径上的边全部断开然后直接建圆方树即可。

这个复杂度是正确的。

下面给个略证：

> 因为只有加边操作，所以任意一个点最多只会被合并一次（因为合并完后就成一个点了）
> 
> 那这样的话复杂度就是 $O(n)$，再加上 LCT 本身单点修改复杂度为 $\log n$，所以均摊后还是 $\log n$。
> 
> 证毕。

然后就变成圆方树上查询树链信息了。
## 代码
```cpp
#include <bits/stdc++.h>
#define ls son[x][0]
#define rs son[x][1]
#define int long long
using namespace std;
const signed N=1000010;
int n,q,tot,ans,top;
int f[N],s[N],son[N][2],st[N],w[N],h[N],stk[N],si[N];
bool tg[N],r[N],mp[N];
static char buf[1000000],*paa=buf,*pd=buf;
#define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
inline signed read(void){
    signed u(0),t(1);char fc(getchar());
    while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
    while(isdigit(fc)) u=(u<<1)+(u<<3)+(fc^48),fc=getchar();
    return u*t;
}
inline void print(signed u)
{
	if(u<0) putchar('-'),u=-u;
	if(u>9) print(u/10);
	putchar(u%10+'0');
}
inline int find(int x){while(x!=h[x]) x=h[x]=h[h[x]];return x;}
inline void swap(int &x,int &y){x^=y;y^=x;x^=y;}
inline void pushtag(int u){s[u]=w[u]=0;tg[u]=1;}
inline bool ntrt(int x){return son[f[x]][1]==x||son[f[x]][0]==x;}
inline void pushup(int x){s[x]=s[ls]+s[rs]+w[x];si[x]=si[ls]+si[rs]+mp[x];}
inline void pushson(int x){swap(ls,rs),r[x]^=1;}
inline void pushdown(int x)
{
	if(tg[x])
	{
        if(ls) pushtag(ls);
        if(rs) pushtag(rs);
        tg[x]=0;
    }
	if(r[x])
	{
		if(ls) pushson(ls);
		if(rs) pushson(rs);
		r[x]=0;
	}
}
inline void rotate(int x)
{
	int y=f[x],z=f[y],k=(son[y][1]==x),w=son[x][!k];
	if(ntrt(y)) son[z][son[z][1]==y]=x;son[x][!k]=y;son[y][k]=w;
	if(w) f[w]=y;f[y]=x;f[x]=z;
	pushup(y);
}
inline void Splay(int x)
{
	int y=x,tot=0,z;st[++tot]=y;
	while(ntrt(y)) st[++tot]=y=f[y];
	while(tot) pushdown(st[tot--]);
	while(ntrt(x))
	{
		y=f[x];z=f[y];
		if(ntrt(y)) rotate((son[y][0]==x)^(son[z][0]==y)?x:y);
		rotate(x);
	}
	pushup(x);
}
inline void access(int x){for(int y=0;x;x=f[y=x]) Splay(x),rs=y,pushup(x);}
inline void makert(int x){access(x);Splay(x);pushson(x);}
inline int findrt(int x)
{
	access(x);Splay(x);
	while(ls) pushdown(x),x=ls;
	Splay(x);return x;
}
inline int split(int x,int y){makert(x);access(y);Splay(y);return s[y];}
inline void link(int x,int y){makert(x);f[x]=y;}
inline void cut(int x,int y)
{
	makert(x);
	if(findrt(y)==x&&f[y]==x&&!son[y][0]) f[y]=son[x][1]=0,pushup(x);
}
inline int query(int u,int v){split(u,v);int res=s[v];pushtag(v);return res;}
inline int zh(int x){x^=ans%n;if(x>n) x%=n;if(!x) x=1;return x;}//这个return x我之前没写没查出来/cf。
inline void dfs(int x)
{
    if(!x) return;pushdown(x);
    dfs(ls);stk[++top]=x;dfs(rs);
}
signed main()
{
	tot=n=read(),q=read();
	for(int i=1;i<=n;i++) h[i]=i,mp[i]=1;
    for(int i=1,op,x,y;i<=q;i++)
	{
        op=read(),x=zh(read()),y=zh(read());
        if(op==1)
            if(find(x)==find(y))
			{
                split(x,y);if(si[y]<=2) continue;
                top=0;dfs(y);tot++;
                for(int i=1;i<top;i++) cut(stk[i],stk[i+1]);
                for(int i=1;i<=top;i++) link(stk[i],tot);
            }
			else link(x,y),h[find(x)]=find(y);
		else if(op==2) Splay(x),w[x]+=y;
        else ans=find(x)==find(y)?query(x,y):0ll,print(ans),puts("");
    }
	return 0;
}
```
