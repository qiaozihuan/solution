## 前言
好玩树剖题。

但是你能不能别再看错题了喵。

广告：[『从入门到入土』树链剖分学习笔记](https://www.luogu.com.cn/article/56o68hfu)。
## 思路分析
先寄一下我看错的部分：**每只蜻蜓都是从根出发的。**

这点就是解题的切入点。

在这个条件保证下，我们知道，如果两个可取的点 $u,v$ 颜色相同且 $u$ 为 $v$ 的祖先，那么 $u$ 严格不劣于 $v$。

考虑下如果不带修怎么做。

那就是我们先对每种颜色最早出现的地方单点 $+1$，然后数根链求和。

然后我们来修改。

修改时我们只关注新被减到 $0$ 的点，因为这些点从可取变成了不可取。

那么我们可以先用线段树维护最小值的方法求出新被减到 $0$ 的点。

具体的，当当前区间的最小值 $>1$ 时就直接打 `tag` 返回，不然就递归直到叶子修改，把 $0$ 的点搞出来同时修改值为 $+\infty$ 防止对以后产生影响。

接下来的问题是当一种颜色目前最优的点没了之后，怎么找到后继的点？

后继的点集，肯定是**一些最近的点**组成的集合。

还是前面的那个 $u$ 不劣于 $v$ 的性质，我们可以考虑预处理出每个点他后继的点集，一直遍历直到找到还可以取的点截止即可。

实现上可以先扔在 vector 里，修改时使用队列遍历。

结合上面那个要维护单点修改，树链查询，我们可以用 BIT+线段树+树剖解决。
## 代码
注意初始值即为 $0$ 的点。

使用了封装的板子，有点丑。
```cpp
#include<bits/stdc++.h>
#define ls (p<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
#define int long long
using namespace std;
const int N=2e6+10,M=2,V=1e9,INF=1e18;
struct BIT//binary_indexed_tree
{
    int c[N],n;BIT(){memset(c,0,sizeof c);}
    void modify(int x,int v){for(;x<=n;x+=x&-x) c[x]+=v;}
    int query(int x){int res=0;for(;x;x-=x&-x) res+=c[x];return res;}
    void mdf(int l,int r,int v){modify(l,v),modify(r+1,-v);}
    int qry(int l,int r){return query(r)-query(l-1);}
}tt;vector<int>cur;
int n,d,a[N],s[N],q[N],mp[N],lst[N];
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
    inline void print(long long x)
    {
        if(x<0) put('-'),x=-x;
        if(x>9) print(x/10);
        put(x%10+'0');
    }
    inline bool chk(char c) { return !(c>='a'&&c<='z'||c>='A'&&c<='Z'||c>='0'&&c<='9'||c=='|'||c=='-'); }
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
namespace tree_decomposition_SGT_Point
{
	int cnt;vector<int> e[N],nxt[N];
	int fa[N],son[N],si[N],dep[N];
	int top[N],id[N],dfn[N];
	struct SGT
	{
		#define ls (p<<1)
		#define rs (p<<1|1)
		#define mid ((l+r)>>1)
		#define pushup(p) (t[p]=min(t[ls],t[rs]))
		#define pushdown(p) (t[ls]+=lz[p],t[rs]+=lz[p],lz[ls]+=lz[p],lz[rs]+=lz[p],lz[p]=0)
		int L,R;
		vector<int> t,lz;//t for tree and lz for lazy tag
		void init(int l,int r)
		{
			t=lz=vector<int>((r-l+10)<<2);
			L=l,R=r;
		}
		void build(int p,int l,int r,int a[],int id[])
		{
			if(p==1) l=L,r=R;
			if(l==r) return t[p]=a[id[l]],void();
			build(ls,l,mid,a,id),build(rs,mid+1,r,a,id);
			pushup(p);
		}
		void modify(int p,int l,int r,int s,int e,int v)
		{
			if(p==1) l=L,r=R;
			if(l>=s&&r<=e&&t[p]>1) return lz[p]+=v,t[p]+=v,void();
			if(l==r)
			{
				if(t[p]>1) return;
				cur.emplace_back(id[l]);
				t[p]=INF;return;
			}pushdown(p);
			if(mid>=s) modify(ls,l,mid,s,e,v);
			if(mid<e) modify(rs,mid+1,r,s,e,v);
			pushup(p);
		}
		#undef ls
		#undef rs
		#undef mid
		#undef pushup
		#undef pushdown
	} sgt;
	inline void init(int l,int r,int a[])
	{
		sgt.init(l,r);
		sgt.build(1,0,0,a,id);
	}
	inline void add(int u,int v) { e[u].emplace_back(v),e[v].emplace_back(u); }
	inline void dfs1(int u,int ff)
	{
		fa[u]=ff,si[u]=1,dep[u]=dep[ff]+1;int t=lst[s[u]];
		if(a[u]) nxt[t].emplace_back(u),lst[s[u]]=u;
		for(auto v:e[u])
		{
			if(v==ff) continue;
			dfs1(v,u);si[u]+=si[v];
			if(si[son[u]]<si[v]) son[u]=v;
		}lst[s[u]]=t;
	}
	inline void dfs2(int u,int topf)
	{
		top[u]=topf,dfn[u]=++cnt,id[cnt]=u;
		if(son[u]) dfs2(son[u],topf);
		for(auto v:e[u])
		{
			if(v==fa[u]||v==son[u]) continue;
			dfs2(v,v);
		}
	}
	inline int LCA(int x,int y)
	{
		while(top[x]!=top[y])
		{
			if(dep[top[x]]<dep[top[y]]) swap(x,y);
			x=fa[top[x]];
		}
		return dep[x]<dep[y]?x:y;
	}
	inline void modify(int x,int y,int w)
	{
		while(top[x]!=top[y])
		{
			if(dep[top[x]]<dep[top[y]]) swap(x,y);
			sgt.modify(1,0,0,dfn[top[x]],dfn[x],w);
			x=fa[top[x]];
		}
		if(dep[x]>dep[y]) swap(x,y);
		sgt.modify(1,0,0,dfn[x],dfn[y],w);
	}
	inline int query(int x,int y)
	{
		int res=0;
		while(top[x]!=top[y])
		{
			if(dep[top[x]]<dep[top[y]]) swap(x,y);
			res+=tt.qry(dfn[top[x]],dfn[x]);
			x=fa[top[x]];
		}
		if(dep[x]>dep[y]) swap(x,y);
		return res+tt.qry(dfn[x],dfn[y]);
	}
}
using namespace tree_decomposition_SGT_Point;
inline void solve()
{
    tt.n=n=read();d=read();for(int i=1;i<=n;i++) a[i]=read();
    for(int i=1;i<=n;i++) s[i]=read();for(int i=1;i<=d;i++) q[i]=read();
    for(int i=1,u;i<n;i++) u=read(),add(u,read());
	dfs1(1,0),dfs2(1,1);init(1,n,a);
	for(auto x:nxt[0]) tt.modify(dfn[x],1);
	for(int i=1;i<=d;i++)
	{
		print(query(1,q[i])),put(' '),modify(1,q[i],-1);
		for(auto s:cur)
		{
			queue<int> q;q.emplace(s);mp[s]=1;
			if(tt.qry(dfn[s],dfn[s])!=1) continue;
			tt.modify(dfn[s],-1);
			while(!q.empty())
			{
				int u=q.front();q.pop();
				if(!mp[u]){tt.modify(dfn[u],1);continue;}
				if(tt.qry(dfn[u],dfn[u])==1) tt.modify(dfn[u],-1);
				for(int v:nxt[u]) q.emplace(v);
			}
		}cur.clear();
	}
}
signed main()
{
    int T=1;
    // T=read();
    while(T--) solve();
    genshin:;flush();return 0;
}
```
