## 前言
前置题目：[P10657 BZOJ4998 星球联盟](https://www.luogu.com.cn/problem/P10657)，其实两个题没有太大的区别。

广告：[『从入门到入土』树链剖分学习笔记](https://www.luogu.com.cn/article/56o68hfu)。
## 思路分析
首先题意不要看错了，题意其实是：**$u$ 到 $v$ 所有路径上覆盖到的点权之和**。

因为有加边，单点修改，所以考虑使用 LCT 来维护。

但是 LCT 是动态树，这个题却可能连出环来，怎么办呢？

缩点嘛，碰到环就缩成一个点，权值也带着改一下。

如果把一坨点缩成一个点 $i$ 了记得记录下原本 $i$ 这个点的权值，不然会挂飞。

并查集记录下合并成啥了就做完了。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+10,V=1e6,INF=0x3f3f3f3f3f3f3f3f,mod=1e9+7;
int n,m,q;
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
struct DSU
{
    vector<int> h;
    void init(int n){h=vector<int>(n+10);for(int i=1;i<=n;i++) h[i]=i;}
    int find(int x){return h[x]==x?x:h[x]=find(h[x]);}
    int merge(int x,int y){x=find(x),y=find(y);h[x]=y;}
}ff,h;
struct LCT
{
	#define ls son[x][0]
	#define rs son[x][1]
	int f[N],son[N][2],st[N],w[N],r[N],s[N],a[N];
	bool ntrt(int x){return son[ff.find(f[x])][1]==x||son[ff.find(f[x])][0]==x;}
	void pushup(int x){s[x]=s[ls]+s[rs]+w[x];}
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
		int y=ff.find(f[x]),z=ff.find(f[y]),k=(son[y][1]==x),w=son[x][!k];
		if(ntrt(y)) son[z][son[z][1]==y]=x;son[x][!k]=y;son[y][k]=w;
		if(w) f[w]=y;f[y]=x;f[x]=z;pushup(y);pushup(x);
	}
	void Splay(int x)
	{
		int y=x,tot=0;st[++tot]=y;
		while(ntrt(y)) st[++tot]=y=ff.find(f[y]);
		while(tot) pushdown(st[tot--]);
		while(ntrt(x))
		{
			y=ff.find(f[x]);int z=ff.find(f[y]);
			if(ntrt(y)) rotate((son[y][0]==x)^(son[z][0]==y)?x:y);
			rotate(x);
		}
	}
	void access(int x){for(int y=0;x;x=ff.find(f[y=x])) Splay(x),rs=y,pushup(x);}
	void makert(int x){access(x);Splay(x);pushson(x);}
	void split(int x,int y){makert(x);access(y);Splay(y);}
	void link(int x,int y){f[x]=y,h.h[h.find(x)]=h.find(y);}
	void dfs(int x,int y)
	{
		if(!x) return;ff.h[x]=y,pushdown(x);
		dfs(ls,y),dfs(rs,y);
	}
	#undef ls
	#undef rs
}lct;
inline void solve()
{
    n=read(),m=read();for(int i=1;i<=n;i++) lct.s[i]=lct.w[i]=lct.a[i]=read();ff.init(n);h.init(n);
	for(int i=1,op,x,y,u;i<=m;i++)
	{
		op=read(),x=read(),y=read();
		if(op==1)
		{
			x=ff.find(x),y=ff.find(y);if(x==y) continue;
			lct.makert(x),lct.access(y),lct.Splay(y);
			if(h.find(x)!=h.find(y)) lct.link(x,y);
			else lct.w[y]=lct.s[y],lct.dfs(y,y),lct.son[y][0]=lct.son[y][1]=0;
		}
		if(op==2)  u=x,x=ff.find(x),lct.Splay(x),lct.w[x]+=y-lct.a[u],lct.a[u]=y,lct.pushup(x);
		if(op==3)
		{
			x=ff.find(x),y=ff.find(y);
			if(h.find(x)!=h.find(y)) put("-1\n");
			else  lct.split(x,y),print(lct.s[y]),put('\n');
		}
	}
}
signed main()
{
    int T=1;while(T--) solve();
    genshin:;flush();return 0;
}
```
