## 前言
duel $2300$ problem 的时候跳到的题，发现洛谷居然在主站里就搬了。

貌似不是很难，经典结论后随便套个树剖/虚树/全局平衡二叉树/LCT 貌似就做完了。

摘自 [杂题选做](https://www.luogu.com.cn/training/518105)。
## 思路分析
整体不好考虑，考虑对于每个点分开考虑。

不难发现，对于点 $x$，设其子树内叶子数为 $y$，则：
1. $y$ 是奇数，此时 $x$ 连向 $fa_x$ 的边至少经过一次。
2. $y$ 是偶数，此时 $x$ 连向 $fa_x$ 的边至少经过一次。

原因很简单，这条边首先要至少经过一次。

1. 如果是奇数，那么剩下的叶子就是偶数个，两两配对即可。
2. 如果是偶数，那么剩下的叶子就是奇数个，两两配对了还剩下一个，那必然要拿到子树外去匹配，所以至少经过两次。

接着考虑怎么修改，还是先分类讨论：
1. 如果加在叶子下，那么就相当于没有修改，不用管即可。
2. 如果加在非叶子下，那么就相当到路径上的奇偶性翻转，考虑用树剖/虚树/全局平衡二叉树/LCT 来维护，这里用的树剖做法。

    考虑线段树怎么维护这个东西，区间 $0,1$ 翻转，数 $1$ 数量，可以考虑先把 $0$ 和 $1$ 的数量都数出来，然后直接交换两个值即可。

接着是对于无解，如果总共有奇数个叶子包是不可能的，因为没法配对。

最后的就是实现细节问题：
1. 根节点不能是叶子，所以根节点的度数不能为 $1$。
2. 因为可能在一个点上挂很多叶子，所以要记得动态修改这个点的度数然后撤销。
3. 根节点往上是没有边的，所以记得答案 $-1$。
## 代码
套了个树剖的板子，可能看起来有点丑。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+10,INF=0x3f3f3f3f3f3f3f3f,mod=1e9+7;
int n,rt,q,a[N],b[N];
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
namespace tree_decomposition_SGT_Point
{
	struct SGT
	{
		#define ls (p<<1)
		#define rs (p<<1|1)
		#define mid ((l+r)>>1)
		#define pushup(p) (t[p]=t[ls]+t[rs],tt[p]=tt[ls]+tt[rs])
		int L,R;vector<int> t,tt,lz,len;//t for tree and lz for lazy tag
		void init(int l,int r){t=lz=len=tt=vector<int>((r-l+10)<<2);L=l,R=r;}
		void build(int p,int l,int r,int a[],int id[])
		{
			if(p==1) l=L,r=R;len[p]=r-l+1;
			if(l==r) return t[p]=!a[id[l]],tt[p]=a[id[l]],void();
			build(ls,l,mid,a,id),build(rs,mid+1,r,a,id);pushup(p);
		}
		void pushson(int p){lz[p]^=1,swap(t[p],tt[p]);}
		void pushdown(int p){if(lz[p]) pushson(ls),pushson(rs);lz[p]=0;}
		void modify(int p,int l,int r,int s,int e)
		{
			if(p==1) l=L,r=R;if(l>=s&&r<=e) return pushson(p),void();pushdown(p);
			if(mid>=s) modify(ls,l,mid,s,e);
			if(mid<e) modify(rs,mid+1,r,s,e);pushup(p);
		}
		int query(int p,int l,int r,int s,int e)
		{
			if(p==1) l=L,r=R;if(l>=s&&r<=e) return t[p];
			pushdown(p);int res=0;
			if(mid>=s) res=query(ls,l,mid,s,e);
			if(mid<e) res+=query(rs,mid+1,r,s,e);
			return res;
		}
		#undef ls
		#undef rs
		#undef mid
		#undef pushup
	} sgt;
	int cnt;vector<int> e[N];
	int fa[N],son[N],si[N],dep[N];
	int top[N],id[N],dfn[N];
	inline void init(int l,int r,int a[])
	{
		sgt.init(l,r);
		sgt.build(1,0,0,a,id);
	}
	inline void add(int u,int v) { e[u].emplace_back(v),e[v].emplace_back(u); }
	inline void dfs1(int u,int ff)
	{
		fa[u]=ff,si[u]=1,dep[u]=dep[ff]+1;if(e[u].size()==1) a[u]=1;
		for(auto v:e[u])
		{
			if(v==ff) continue;
			dfs1(v,u);si[u]+=si[v];a[u]^=a[v];
			if(si[son[u]]<si[v]) son[u]=v;
		}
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
	inline void modify(int x)
	{
		while(top[x]!=rt) sgt.modify(1,0,0,dfn[top[x]],dfn[x]),x=fa[top[x]];
		sgt.modify(1,0,0,1,dfn[x]);
	}
}
using namespace tree_decomposition_SGT_Point;
inline void solve()
{
	n=read(),q=read();for(int i=1,u,v;i<n;i++) u=read(),v=read(),add(u,v);
	for(int i=1;i<=n;i++) if(e[i].size()>1){rt=i;break;}
	dfs1(rt,0);dfs2(rt,rt);init(1,n,a);
	for(int i=1,k,f;i<=q;i++)
	{
		k=read();f=a[rt];
		for(int j=1;j<=k;j++) b[j]=read();
		for(int j=1;j<=k;j++){if(e[b[j]].size()>1)  modify(b[j]),f^=1;e[b[j]].emplace_back(INF);}
		print(f?-1:n-2+k+sgt.t[1]);put('\n');
		for(int j=1;j<=k;j++){e[b[j]].pop_back();if(e[b[j]].size()>1) modify(b[j]);}
	}
}
signed main()
{
    int T=1;while(T--) solve();
    genshin:;flush();return 0;
}
```
