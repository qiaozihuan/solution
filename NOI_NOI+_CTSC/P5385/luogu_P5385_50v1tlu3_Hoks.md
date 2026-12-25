## 前言
好久没写 LCT 感觉要退化了。

重温了一遍发现还是好写的，不过神仙思路题没想到怎么做。

广告：[『从入门到入土』树链剖分学习笔记](https://www.luogu.com.cn/article/56o68hfu)。
## 思路分析
题意就是一段区间的边连上后求连通块个数，但是强制在线。

因为强制在线~~以及标签~~，首先想到 LCT。

但是 LCT 维护的是动态森林，和图/连通块有什么关系啊。

因为树是 $n$ 个点 $n-1$ 条边，所以一个森林里，每多一颗树，点数和边数之差就会 $+1$。

也就是，对于一个 $n$ 个点 $m$ 条边的森林，其中连通块数便为 $n-m$。

接着考虑下询问，即变为了 $l,r$ 这个区间有多少条边在森林中。

在线不太好做，考虑先预处理出来再去在线查询回答。

考虑用 LCT 维护一个动态森林，按照顺序加边。

如果新加入的一条边成环，就去掉环上最前面加入的一条边，这样就能保证目前维护的这个森林的边的区间 $[l,r]$ 是最小的。

而存储答案，则考虑主席树，维护整个值域 $[1,m]$ 即可。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+10,V=1e5,INF=0x3f3f3f3f,mod=1e9+7;
int n,m,q,t,ans,x[N],y[N];
namespace Fast_IO
{
    static char buf[1000000],*paa=buf,*pd=buf,out[10000000];int length=0;
    #define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
    inline int read()
    {
        int x(0),t(1);char fc(getchar());
        while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
        while(isdigit(fc)) x=(x<<1)+(x<<3)+(fc^48),fc=getchar();
        return x*t;
    }
    inline void flush(){fwrite(out,1,length,stdout);length=0;}
    inline void put(char c){if(length==9999999) flush();out[length++]=c;}
    inline void put(string s){for(char c:s) put(c);}
    inline void print(int x)
    {
        if(x<0) put('-'),x=-x;
        if(x>9) print(x/10);
        put(x%10+'0');
    }
    inline bool chk(char c) { return !(c>='a'&&c<='z'||c>='A'&&c<='Z'||c>='0'&&c<='9'); }
    inline bool ck(char c) { return c!='\n'&&c!='\r'&&c!=-1&&c!=' '; }
    inline void rd(char s[],int&n)
    {
        s[++n]=getchar();
        while(chk(s[n])) s[n]=getchar();
        while(ck(s[n])) s[++n]=getchar();
        n--;
    }
}
using namespace Fast_IO;
struct LCT
{
	#define ls son[x][0]
	#define rs son[x][1]
	int f[N],s[N],son[N][2],st[N],w[N],r[N];
	bool ntrt(int x){return son[f[x]][1]==x||son[f[x]][0]==x;}
	void pushup(int x){s[x]=min(s[ls],min(s[rs],w[x]));}
	void pushson(int x){swap(ls,rs),r[x]^=1;}
	void pushdown(int x)
	{
		if(r[x])
		{
			if(ls) pushson(ls);
			if(rs) pushson(rs);
			r[x]=0;
		}
	}
	void rotate(int x)
	{
		int y=f[x],z=f[y],k=(son[y][1]==x),w=son[x][!k];
		if(ntrt(y)) son[z][son[z][1]==y]=x;son[x][!k]=y;son[y][k]=w;
		if(w) f[w]=y;f[y]=x;f[x]=z;
		pushup(y);
	}
	void Splay(int x)
	{
		int y=x,tot=0;st[++tot]=y;
		while(ntrt(y)) st[++tot]=y=f[y];
		while(tot) pushdown(st[tot--]);
		while(ntrt(x))
		{
			y=f[x];int z=f[y];
			if(ntrt(y)) rotate((son[y][0]==x)^(son[z][0]==y)?x:y);
			rotate(x);
		}
		pushup(x);
	}
	void access(int x){for(int y=0;x;x=f[y=x]) Splay(x),rs=y,pushup(x);}
	void makert(int x){access(x);Splay(x);pushson(x);}
	int findrt(int x)
	{
		access(x);Splay(x);
		while(ls) pushdown(x),x=ls;
		Splay(x);return x;
	}
	void split(int x,int y){makert(x);access(y);Splay(y);}
	void link(int x,int y){makert(x);f[x]=y;}
	void cut(int x,int y){split(x,y);f[x]=son[y][1]=0;}
	#undef ls
	#undef rs
}lct;
struct Persistant_Segment_Tree
{
    #define mid ((l+r)>>1)
    #define ls (lc[p])
    #define rs (rc[p])
    int cnt;vector<int>s,lc,rc,rt;
    void init(int l,int r){s=lc=rc=vector<int>((r-l+10)<<5),rt=vector<int>(r-l+10);}
	void modify(int &p,int l,int r,int x,int v)
    {
        int rt=++cnt;lc[rt]=ls;rc[rt]=rs;
    	s[rt]=s[p]+v;p=rt;if(l==r) return;
        if(x<=mid) modify(ls,l,mid,x,v);
        else modify(rs,mid+1,r,x,v);
    }
    int query(int p,int l,int r,int st,int e)
    {
    	if(l>=st&&r<=e) return s[p];int res=0;
    	if(mid>=st) res+=query(ls,l,mid,st,e);
    	if(mid<e) res+=query(rs,mid+1,r,st,e);
        return res;
    }
}sgt;
signed main()
{
	n=read(),m=read(),q=read(),t=read();memset(lct.w,0x3f,sizeof lct.w);memset(lct.s,0x3f,sizeof lct.s);
	for(int i=1;i<=m;i++) x[i]=read(),y[i]=read(),lct.w[i+n]=lct.s[i+n]=i;sgt.init(1,m);
	for(int i=1;i<=m;i++)
	{
		sgt.rt[i]=sgt.rt[i-1];if(!(x[i]^y[i])) continue;
		sgt.modify(sgt.rt[i],1,m,i,1);
		if(lct.findrt(x[i])==lct.findrt(y[i]))
		{
			lct.split(x[i],y[i]);int del=lct.s[y[i]];
			lct.cut(x[del],del+n);lct.cut(y[del],del+n);
			sgt.modify(sgt.rt[i],1,m,del,-1);
		}lct.link(x[i],i+n);lct.link(y[i],i+n);
	}
	for(int i=1,l,r;i<=q;i++)
	{
		l=read(),r=read();
		if(t) l=(l+ans)%m+1,r=(r+ans)%m+1;
		if(l>r) swap(l,r);
		print(ans=(n-sgt.query(sgt.rt[r],1,m,l,r)));put('\n');
	}
    genshin:;flush();return 0;
}
```
