## 前言
洛谷居然搬了一车的 LCT 题，有点开心的。

其实是可以不用 LCT 的但是我还要写长跑，并且我只会 LCT 搞搞了，所以就 LCT 冲了。

广告：[『从入门到入土』树链剖分学习笔记](https://www.luogu.com.cn/article/56o68hfu)。
## 思路分析
题目就是求连了这条边后，边两端点是否在同一个边双里。

如果在输出边双里有几个点，如果不在输出 `No`。

动态连边，直接无脑上 LCT 搞定。

接着考虑边双的问题。

边双，考虑连边的时候，如果发现左右两端点已经连通。

就把路径上所有点拿出来，缩点。

因为缩点可能进行多次，所以并查集维护一下。

还是挺容易挂的，记得给 LCT 中所有调用到 fa 的换成并查集的 fa。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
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
    inline bool chk(char c) { return !(c>='a'&&c<='z'||c>='A'&&c<='Z'||c>='0'&&c<='9'||c=='.'||c=='$'||c=='#'); }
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
	int f[N],son[N][2],st[N],w[N],r[N];
	bool ntrt(int x){return son[ff.find(f[x])][1]==x||son[ff.find(f[x])][0]==x;}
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
		if(w) f[w]=y;f[y]=x;f[x]=z;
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
	void access(int x){for(int y=0;x;x=ff.find(f[y=x])) Splay(x),rs=y;}
	void makert(int x){access(x);Splay(x);pushson(x);}
	void split(int x,int y){makert(x);access(y);Splay(y);}
	void link(int x,int y){makert(x);f[x]=y,h.h[h.find(x)]=h.find(y);}
	void dfs(int x,int y)
	{
		if(!x) return;ff.h[x]=y,w[y]+=w[x];
		dfs(ls,y),dfs(rs,y);
	}
	int add(int x,int y)
	{
		x=ff.find(x),y=ff.find(y);if(x==y) return w[x];
		if(h.find(x)!=h.find(y)) return link(x,y),-1;
		makert(x),access(y),Splay(y);dfs(son[y][0],y);return w[y];
	}
	#undef ls
	#undef rs
}lct;
inline void solve()
{
    n=read(),m=read(),q=read();ff.init(n);h.init(n);for(int i=1;i<=n;i++) lct.w[i]=1;
	for(int i=1,x,y;i<=m;i++) x=read(),y=read(),lct.add(x,y);
    for(int i=1,x,y,ans;i<=q;i++) x=read(),y=read(),ans=lct.add(x,y),(~ans)?print(ans):put("No"),put('\n');
}
signed main()
{
    int T=1;while(T--) solve();
    genshin:;flush();return 0;
}
```
