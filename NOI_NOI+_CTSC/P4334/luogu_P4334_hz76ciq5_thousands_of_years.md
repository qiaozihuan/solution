树剖判连通性还是太吃操作了，来试试主播的 LCT 大法吧！

题意：给你一个无向图，当断开某条边或某个点时，判断两个点是否连通。

## Solution

众所周知，LCT 有判动态树连通性的作用，可惜这是一张图，总不能用[黑色模板](https://www.luogu.com.cn/problem/P5247)来过紫色题吧。

我们注意到这是一个虚假的删除操作，并没有删除，所以图的形态没有发生变化。我们有一种将图变成树的方法：[圆方树](https://oi-wiki.org/graph/block-forest/)，这样我们的 LCT 就可以派上用场了。

关于一操作，我们将删除这条边取出来，由于这是圆方树，所以应该是两条分别连上方点的边。感觉有点麻烦？但是你这是 LCT，你直接 split 一下就可以了。接着，我们知道点双连通分量的定义：图中任意两不同点之间都有至少两条点不重复的路径。如果方点的度大于 $2$ 了，那么这个删除就是无效的，就可以直接输出 `yes` 了。否则就可以直接删除，判一下连通性，还原即可。

关于二操作，你直接遍历删除点它的每一个相邻节点，断开边，判一下连通性，还原。你说这复杂度没保证？你给它离线下来排个序不就好了吗。

这就做完了，关于 LCT 你直接把你封装好的拖过来吧！

## Code

```cpp
#include<bits/stdc++.h>
namespace fast_IO {
#define IOSIZE 100000
	char ibuf[IOSIZE], obuf[IOSIZE], *p1 = ibuf, *p2 = ibuf, *p3 = obuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
#define isdigit(ch) (ch>47&&ch<58)
#define isspace(ch) (ch<33)
	template<typename T> inline T read() { T s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s * w; }
	template<typename T> inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
	template<typename T> inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
	inline bool read(char &s) { while (s = getchar(), isspace(s)); return true; }
	inline bool read(char *s) { char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) *s++ = ch, ch = getchar(); *s = '\000'; return true; }
	inline void print(char x) { putchar(x); }
	inline void print(char *x) { while (*x) putchar(*x++); }
	inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
	inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) s += ch, ch = getchar(); return true; }
	inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
	inline bool read(bool &b) { char ch; while(ch=getchar(), isspace(ch)); b=ch^48; return true; }
	inline void print(bool b) { putchar(b+48); }
	template<typename T, typename... T1> inline int read(T& a, T1&... other) { return read(a) + read(other...); }
	template<typename T, typename... T1> inline void print(T a, T1... other) { print(a), print(other...); }
	struct Fast_IO { ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); } } io;
	template<typename T> Fast_IO& operator >> (Fast_IO &io, T &b) { return read(b), io; }
	template<typename T> Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
#define cout io
#define cin io
#define endl '\n'
} using namespace fast_IO;
using namespace std;
const int N=2e6+9;
namespace LCT
{
#define ls(uuu) (e[uuu].ch[0])
#define rs(uuu) (e[uuu].ch[1])
//	int root,tot;
	struct Node{
		int ch[2];
		int ff;
		int val;
		int lazy;
	}e[N];
	inline bool isroot(int u) {
		int ff=e[u].ff;
		return ((ls(ff)!=u) && (rs(ff)!=u));
	}
	inline void reverse(int x)
	{
		if(!x)
			return ;
		swap(ls(x),rs(x));
		e[x].lazy^=1;
	}
	inline void push_down(int x)
	{
		if(e[x].lazy)
		{
			reverse(ls(x));
			reverse(rs(x));
			e[x].lazy=0;
		}
	}
	inline void alldown(int x)
	{
		if(!isroot(x))
			alldown(e[x].ff);
		push_down(x);
	}
	inline void rotate(int x)
	{
		int y=e[x].ff;
		int z=e[y].ff;
		int k=(e[y].ch[1]==x);
		if(!isroot(y))
			e[z].ch[e[z].ch[1]==y]=x;
		e[x].ff=z;
		e[y].ch[k]=e[x].ch[k^1];
		if(e[x].ch[k^1])
			e[e[x].ch[1^k]].ff=y;
		e[x].ch[k^1]=y;
		e[y].ff=x; 
	}
	inline void splay(int x)
	{
		alldown(x);
		while(!isroot(x))
		{
			int y=e[x].ff;
			int z=e[y].ff;
			if(!isroot(y))
				(ls(y)==x)^(ls(z)==y)?rotate(x):rotate(y);
			rotate(x); 
		}
	} 
	inline void access(int x)
	{
		int temp=0;
		while(x)
		{
			splay(x);
			rs(x)=temp;
			temp=x;
			x=e[x].ff;
		}
	}
	inline void makeroot(int x)
	{
		access(x);
		splay(x);
		reverse(x);
	}
	inline int findroot(int x)
	{
		access(x);
		splay(x);
		while(ls(x)) push_down(x),x=ls(x);
		splay(x);
		return x;
	}
	inline void link(int x,int y)
	{
		makeroot(x);
		if(findroot(y)==x) return ;
		e[x].ff=y;
	}
	inline void split(int x,int y)
	{
		makeroot(x);
		access(y);
		splay(y);
	}
	inline bool cut(int x,int y)
	{
		split(x,y);
		if(ls(y)!=x ||rs(x)) return 0;
		e[x].ff=ls(y)=0;
		return 1;
	}
	inline bool liantong(int x,int y)
	{
		return (findroot(x)==findroot(y));
	}
	inline int lca(int x,int y)
	{
		access(x);
		int ans;
		int temp=0;
		while(y)
		{
			splay(y);
			rs(y)=temp;
			ans=y;
			temp=y;
			y=e[y].ff;
		}
		return ans;
	}
	int st[N],num;
	inline void print(int now) {
		if(now) {
			push_down(now);
			print(ls(now));
			st[++num]=now;
			print(rs(now));
		}
	}
}
struct Node{
	int ne,to;
}e[N];
const int M=2e5+9;
vector<int> V[M];
int h[M],cnt;
void add(int u,int v)
{
	e[++cnt].ne=h[u];
	e[cnt].to=v;
	h[u]=cnt;
}
struct nn{
	int a,b,c,id;
}ee[N];
int num[M],zhan[M],low[M],dfn=0,tot,tt,ans[N],val[N];
void tarjan(int u)
{
	num[u]=low[u]=++dfn;
	zhan[tt++]=u;
	for(auto v:V[u])
	{
		if(!num[v])
		{
			tarjan(v);
			low[u]=min(low[u],low[v]);
			if(low[v]==num[u])
			{
				int x;
				++tot;
				do{
					x=zhan[--tt];
					LCT::link(x,tot);
					add(tot,x);
					add(x,tot);
					val[tot]++;
				}while(v!=x) ;
				val[tot]++;
				add(tot,u);
				add(u,tot);
				LCT::link(u,tot);
			}
		}
		else
			low[u]=min(low[u],num[v]);
	}
}
inline bool cmp(nn aa,nn bb)
{
	return aa.c<bb.c;
}
signed main()
{
	int n,m;
	cin>>n>>m;
	tot=n;
	for(int i=1;i<=m;i++)
	{
		int u,v;
		cin>>u>>v;
		V[u].push_back(v);
		V[v].push_back(u);
	}
	for(int i=1;i<=n;i++)
		if(!num[i]) tarjan(i);
	int q,qq=0;
	cin>>q;
	for(int j=1;j<=q;j++)
	{
		int opt,a,b,c,d;
		cin>>opt>>a>>b>>c;
		if(opt==1)
		{
			cin>>d;
			LCT::split(c,d);
			LCT::num=0;
			LCT::print(d);
			int maxx=max({LCT::st[1],LCT::st[2],LCT::st[3]});
			if(val[maxx]>2)
			{
				ans[j]=1;
				continue;
			}
			bool io1=LCT::cut(LCT::st[1],LCT::st[2]);
			bool io2=LCT::cut(LCT::st[2],LCT::st[3]);
			bool io3=LCT::cut(LCT::st[3],LCT::st[1]);
			if(LCT::liantong(a,b))
			{
				ans[j]=1;
			}
			else
				ans[j]=0;
			if(io1)
				LCT::link(LCT::st[1],LCT::st[2]);
			if(io2)
				LCT::link(LCT::st[2],LCT::st[3]);
			if(io3)
				LCT::link(LCT::st[3],LCT::st[1]);
		}
		else
		{
			++qq;
			ee[qq].a=a;
			ee[qq].b=b;
			ee[qq].c=c;
			ee[qq].id=j;
		}
	}
	sort(ee+1,ee+1+qq,cmp);
	for(int j=1;j<=qq;j++)
	{
		int a=ee[j].a,b=ee[j].b,c=ee[j].c;
		if(ee[j-1].c!=ee[j].c)
		for(int i=h[c];i;i=e[i].ne)
		{
			int v=e[i].to;
			LCT::cut(c,v);
		}
		if(LCT::liantong(a,b))
		{
			ans[ee[j].id]=1;
		}
		else
			ans[ee[j].id]=0;
		if(ee[j].c!=ee[j+1].c)
		for(int i=h[c];i;i=e[i].ne)
		{
			int v=e[i].to;
			LCT::link(c,v);
		}
	}
	for(int i=1;i<=q;i++)
	{
		if(ans[i])
			cout<<"yes"<<endl;
		else
			cout<<"no"<<endl;
	}
	return 0;
}
```
