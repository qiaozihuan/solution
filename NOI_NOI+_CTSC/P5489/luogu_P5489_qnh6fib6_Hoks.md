## 前言
LCT 题单里的，刚好我的[总结文章](https://www.luogu.com.cn/blog/Hok/cute-tree-decomposition)里把这题当做了练习题，就写篇题解吧。

这道题是真的折磨玩意，个人调题情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/pz0ftqga.png)

4:22后面我没调了，最后是21:30继续开始调的。
## 题意分析
题目的意思就是要实现动态割边/动态割点。

这两玩意都是有板子题的，分别是[P2542 [AHOI2005] 航线规划](https://www.luogu.com.cn/problem/P2542)和[P5622 [DBOI2019] 巫女的职责](https://www.luogu.com.cn/problem/P5622)。

前者为割边，后者为割点。

但是为了题解的完整性，还是讲下如何实现动态割边割点吧。

对于割边而言：

考虑先缩个点，把每个点双缩成一个点。

那么查询的时候就是链长度 $-1$（为什么是这样请读者自行推敲一二）。

然后是对于割点：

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

至此，这题的解决方法已经有了，接着就是实现了。

因为割边和割点都会改变树的形态，所以我们要造两颗 LCT，这也就是最折磨的地方了。

给点个人写挂的感受与建议：能不公用的东西就别公用，一公用函数整个炸光！

代码很丑，整合了下前面说的两道模板题。
## 代码
```cpp
#include <bits/stdc++.h>
#define ls son[x][0]
#define rs son[x][1]
#define int long long
using namespace std;
const int N=200010;
int n,q,lst,ans;
int h[N];
inline int find(int x){return x==h[x]?x:h[x]=find(h[x]);}
namespace LCT1
{
	int tot,f[N],s[N],son[N][2],st[N],w[N];bool r[N],tg[N];
	inline bool ntrt(int x){return son[f[x]][1]==x||son[f[x]][0]==x;}
	inline void pushup(int x){s[x]=s[ls]+s[rs]+w[x];}
	inline void pushtag(int u){s[u]=w[u]=0;tg[u]=1;}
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
	inline void cut(int x,int y){makert(x);access(y);Splay(y);f[x]=son[y][0]=0,pushup(y);}
	inline void link(int x,int y){makert(x);f[x]=y;}
	inline void lk(int u,int v)
	{
		int x=find(u),y=find(v);
		if(x==y) makert(u),access(v),Splay(v),pushtag(v);
		else tot++,w[tot]=1,link(u,tot),link(tot,v);
	}
	inline int qr(int x,int y){return find(x)==find(y)?split(x,y):-1ll;}
}
namespace LCT2
{
	int tot,top;
	int f[N],s[N],son[N][2],st[N],stk[N],w[N];bool r[N];
	inline bool ntrt(int x){return son[f[x]][1]==x||son[f[x]][0]==x;}
	inline void pushup(int x){s[x]=s[ls]+s[rs]+w[x];}
	inline void pushson(int x){swap(ls,rs),r[x]^=1;}
	inline void pushdown(int x)
	{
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
	inline void cut(int x,int y){makert(x);access(y);Splay(y);f[x]=son[y][0]=0,pushup(y);}
	void dfs(int x){if(x) pushdown(x),dfs(ls),stk[++top]=x,dfs(rs);}
	inline void lk(int x,int y)
	{
		if(find(x)==find(y))
		{
            split(x,y);if(s[y]<=2) return;
            top=0;dfs(y);tot++;
            for(int i=1;i<top;i++) cut(stk[i],stk[i+1]);
			for(int i=1;i<=top;i++) link(stk[i],tot);
        }
		else link(x,y),h[find(y)]=find(x);
	}
	inline int qr(int x,int y){return find(x)==find(y)?split(x,y):-1ll;}
}
static char buf[1000000],*paa=buf,*pd=buf;
//#define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
inline int read(void){
    int x(0),t(1);char fc(getchar());
    while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
    while(isdigit(fc)) x=(x<<1)+(x<<3)+(fc^48),fc=getchar();
    return x*t;
}
inline void print(int x)
{
	if(x<0) putchar('-'),x=-x;
	if(x>9) print(x/10);
	putchar(x%10+'0');
}
inline int zh(int x){return x^lst;}
signed main()
{
	LCT1::tot=LCT2::tot=n=read(),q=read();
	for(int i=1;i<=n;i++) h[i]=i,LCT2::w[i]=1;
	for(int i=1,op,x,y;i<=q;i++)
	{
		op=read(),x=zh(read()),y=zh(read());
		if(op==1) LCT1::lk(x,y),LCT2::lk(x,y);
		if(op==2)
		{
			ans=LCT1::qr(x,y);print(ans),puts("");
			if(ans!=-1) lst=ans;
		}
		if(op==3)
		{
			ans=LCT2::qr(x,y);print(ans),puts("");
			if(ans!=-1) lst=ans;
		}
	}
	return 0;
}
```
