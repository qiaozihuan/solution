懒人默认 $nq$ 同阶。

题目描述极其简单，但是题目非常的难。

首先我们考虑一个性质：有点集 $A$ 与 $B$，设其直径分别为 $(a,b)$ 和 $(c,d)$，则其合并后的直径 $(s,t)$ 满足 $s,t \in \{a,b,c,d\}$。

我们利用线段树维护点集来解决问题，每次的合并明显是 $O(\log n)$ 的，因此我们用 $O(n \log^2 n)$ 解决了这个问题（无修改）。

那么带修改呢？树剖，将距离刻画为 $dis_x+dis_y-2dis_{\operatorname{lca}(x,y)}$，我们维护 $dis$ 就会发现其实修改边权等价于子树加，容易用 BIT 解决。

考虑一下哪些 segtree 上的节点的最大直径被改变了，注意到子树内和子树外的最大直径不会变化，只需要处理一半在子树内，一半在子树外的就行了。（这部分表述参考了第一篇题解，也是本题最为重要的观察）

总结：树剖，使用 segtree 维护直径，使用 BIT 维护 dis，每次修改只处理一半在子树内，一半在子树外的就行了。

这里我采用树剖处理了 lca，并且很多实现细节参考了第一篇题解（主要是边权的处理方面），可以说我是 ctj 了！

另注：为了方便改一些东西，我们使用邻接表。

这是 $O(n \log^2 n)$ 的做法，代码如下：

```cpp
// Problem: P6845 [CEOI2019] Dynamic Diameter
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P6845
// Memory Limit: 1 MB
// Time Limit: 3000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

#include<bits/stdc++.h>
using namespace std;
namespace gza{
	#define int long long
	#define pb push_back
	#define MT int TTT=R;while(TTT--)
	#define pc putchar
	#define R read()
	#define fo(i,a,b) for(int i=a;i<=b;i++)
	#define rep(i,a,b) for(int i=a;i>=b;i--)
	#define m1(a,b) memset(a,b,sizeof a)
	namespace IO
	{
		inline int read()
		{
		    int x=0;
		    char ch=getchar();
		    bool f=0;
		    while(!isdigit(ch)){if(ch=='-') f=1;ch=getchar();}
		    while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
		    if(f) x=-x;
		    return x;    
		}
		template<typename T> inline void write(T x)
		{
		    if(x<0) pc('-'),x=-x;
		    if(x>9) write(x/10);
		    pc(x%10+'0');
		}
	};
	using namespace IO;
	
	const int N=1e5+10,M=2e5+10;
	int n,q,W;
	int h[N],w[M],e[M],ne[M],idx=1;
	int dis[N],go[N];
	void add()
	{
		int a=R,b=R;
		idx++,e[idx]=b,ne[idx]=h[a],h[a]=idx;
		idx++,e[idx]=a,ne[idx]=h[b],h[b]=idx;
		w[idx>>1]=R;
	}
	int dep[N],siz[N],fa[N],son[N],top[N],dfn[N],id[N],cnt;
	void dfs1(int u,int f)
	{
		fa[u]=f,dep[u]=dep[f]+1,siz[u]=1;
		for(int i=h[u];i;i=ne[i])
		{
			int j=e[i];
			if(j!=f)
			{
				dis[j]=dis[u]+w[i>>1],go[i>>1]=j;
				dfs1(j,u);
				if(siz[j]>siz[son[u]]) son[u]=j;
				siz[u]+=siz[j];
			}
		}
	}
	void dfs2(int u,int f)
	{
		top[u]=f,dfn[u]=++cnt,id[cnt]=u;
		if(!son[u]) return;
		dfs2(son[u],f);
		for(int i=h[u];i;i=ne[i])
		{
			int j=e[i];
			if(j!=fa[u]&&j!=son[u]) dfs2(j,j);
		}
	}
	int lca(int a,int b)
	{
		while(top[a]!=top[b])
		{
			if(dep[top[a]]<dep[top[b]]) swap(a,b);
			a=fa[top[a]];
		}
		if(dep[a]>dep[b]) swap(a,b);
		return a;
	}
	#define now tr[u]
	#define ls tr[u<<1]
	#define rs tr[u<<1|1]
	#define PII pair<int,int>
	namespace finwick_tree{
		int tr[N];
		void update(int x,int c)
		{
			for(;x<=n;x+=(x&-x)) tr[x]+=c;
		}
		int query(int x)
		{
			int res=dis[id[x]];
			for(;x;x-=(x&-x)) res+=tr[x];
			return res;
		}
		void update(int x,int y,int w)
		{
			update(x,w),update(y+1,-w);
		}
	}
	int Dis(PII a)
	{
		return finwick_tree::query(dfn[a.first])+finwick_tree::query(dfn[a.second])-2*finwick_tree::query(dfn[lca(a.first,a.second)]);
	}
	namespace segtree{
		PII tr[N<<2];
		PII merge(const PII& a,const PII& b)
		{
			pair<int,int> p[6]={a,b,{a.first,b.first},{a.first,b.second},{a.second,b.first},{a.second,b.second}};
			int dis[6];
			fo(i,0,5) dis[i]=Dis(p[i]);
			return p[max_element(dis,dis+6)-dis];
		}
		void build(int u,int l,int r)
		{
			if(l==r) tr[u]={id[l],id[r]};
			else
			{
				int mid=l+r>>1;
				build(u<<1,l,mid),build(u<<1|1,mid+1,r);
				now=merge(ls,rs);
			}
		}
		void update(int u,int nl,int nr,int l,int r)
		{
			if(nl==l&&nr==r) return;
			int mid=nl+nr>>1;
			if(r<=mid) update(u<<1,nl,mid,l,r);
			else if(l>mid) update(u<<1|1,mid+1,nr,l,r);
			else update(u<<1,nl,mid,l,mid),update(u<<1|1,mid+1,nr,mid+1,r);
			now=merge(ls,rs);
		}
	}
	void main(){
		n=R,q=R,W=R;
		fo(i,2,n) add();
		dfs1(1,0),dfs2(1,1);
		segtree::build(1,1,n);
		int last=0;
		while(q--)
		{
			int e=(R+last)%(n-1)+1;
			int v=(R+last)%W;
			finwick_tree::update(dfn[go[e]],dfn[go[e]]+siz[go[e]]-1,v-w[e]),w[e]=v;
			segtree::update(1,1,n,dfn[go[e]],dfn[go[e]]+siz[go[e]]-1);
			write(last=Dis(segtree::tr[1])),puts("");
		}
	}
}
signed main(){
	gza::main();
}
```
