## 简要题意

给定一个有 $n$ 个节点的树，每个点有一个点权 $p_i$，保证 $p_i$ 是一个 $1\sim n$ 的排列。

现在从 $p_x = n$ 的点 $x$ 出发，设当前位置为点 $pos$，每次选择以 $pos$ 为根的一颗子树，跳到这颗子树中点权最大的点，然后删掉 $pos$，直到没有与 $pos$ 相邻的点。

最大化经过的边的数量。

## 解题思路

我们考虑直接维护这个东西。

我们要维护子树信息，考虑使用线段树和 dfn 序。我们先钦定一个点为根，然后跑一遍 dfn，跑出每一个点的 dfn 序是多少。我们知道一个点的子树中的点的 dfn 序是一个区间，那么我们直接用线段树维护就可以单次 $O(\log n)$ 查出一个点的子树中点权最大的点的编号。

考虑对于跳一次 $pos$，我们接下来能选择的点就是从 $pos$ 跳过来的整颗子树。我们在 dfs 的时候记录我们当前所在的子树的根，记为 $f$。

此时我们从 $pos$ 做它的每一颗子树，对于 $pos$ 的每一个儿子，这个是可以直接递归下去做的。所以我们考虑怎么维护以 $f$ 为根的子树减去以 $pos$ 为根的子树的连通块的贡献。考虑先做 $pos$ 的儿子，我们每次递归到一个点的时候，我们就在线段树上把这个点清零。这样我们再做 $pos$ 子树外的点的时候，就不会被子树内的点影响了。于是我们就可以直接递归下去，每次加上跳的贡献并且对答案取一个 $\max$ 就好了。

维护两点间的距离使用树剖或者 ST 表什么的都可以。

每个点只会做一次，所以复杂度是 $O(n\log n)$ 的。

注意要开 `long long`，不然会挂分。

## 参考代码

```cpp
#include<bits/stdc++.h>
#define rg register
#define int long long
#define ll long long
#define ull unsigned long long
using namespace std;
namespace awa
{
	namespace IO
    {
        //fastIO
    }using namespace IO;

    const int N=2e5;

    int n,h[N+5];
    struct edge{int to,nxt;}e[N<<1];int head[N+5],cnt;
    inline void add(const int u,const int v){e[++cnt]={v,head[u]},head[u]=cnt;}

    int siz[N+5],son[N+5],dep[N+5],fa[N+5],top[N+5],dfn[N+5],dnt,mp[N+5];
    void dfs1(const int u)
    {
        dep[u]=dep[fa[u]]+1,siz[u]=1;
        for(rg int i=head[u],v;i;i=e[i].nxt)
        {
            v=e[i].to;if(v==fa[u]) continue;
            fa[v]=u,dfs1(v),siz[u]+=siz[v];
            if(siz[v]>siz[son[u]]) son[u]=v;
        }
    }
    void dfs2(const int u,const int tp)
    {
        top[u]=tp,mp[dfn[u]=++dnt]=u;if(!son[u]) return ;
        dfs2(son[u],tp);
        for(rg int i=head[u],v;i;i=e[i].nxt)
            {v=e[i].to;if((v^fa[u])&&(v^son[u])) dfs2(v,v);}
    }

    inline int LCA(int x,int y)
    {
        while(top[x]^top[y])
        {
            if(dep[top[x]]<dep[top[y]]) swap(x,y);
            x=fa[top[x]];
        }return dep[x]<dep[y]?x:y;
    }

    #define ls (x<<1)
    #define rs (x<<1|1)
    #define mid (l+r>>1)
    struct node{int val,id;}tree[N<<2];
    inline bool operator<(const node& x,const node& y){return x.val<y.val;}
    inline void push_up(const int x){tree[x]=max(tree[ls],tree[rs]);}
    void build(const int x,const int l,const int r)
    {
        if(l==r) return tree[x]={h[mp[l]],mp[l]},void();
        build(ls,l,mid),build(rs,mid+1,r),push_up(x);
    }
    void modify(const int x,const int l,const int r,const int pos)
    {
        if(l==r) return tree[x]={0,0},void();
        if(pos<=mid) modify(ls,l,mid,pos);
        else modify(rs,mid+1,r,pos);
        push_up(x);
    }
    node query(const int x,const int l,const int r,const int L,const int R)
    {
        if(L<=l&&r<=R) return tree[x];
        node res={0,0};
        if(L<=mid) res=max(res,query(ls,l,mid,L,R));
        if(R>mid) res=max(res,query(rs,mid+1,r,L,R));
        return res;
    }

    int dfs(const int u,const int f)
    {
        modify(1,1,n,dfn[u]);ll res=0,tmp,dis;
        for(rg int i=head[u],v;i;i=e[i].nxt)
        {
            v=e[i].to;if(v==fa[u]) continue;
            tmp=query(1,1,n,dfn[v],dfn[v]+siz[v]-1).id;
            if(!tmp) continue;
            dis=dep[u]+dep[tmp]-(dep[LCA(u,tmp)]<<1);
            res=max(res,dis+dfs(tmp,v));
        }
        if(u^f)
        {
            tmp=query(1,1,n,dfn[f],dfn[f]+siz[f]-1).id;
            dis=dep[u]+dep[tmp]-(dep[LCA(u,tmp)]<<1);
            res=max(res,dis+dfs(tmp,f));
        }
        return res;
    }

	inline void qwq()
	{
        cin>>n;for(rg int i=1;i<=n;++i) cin>>h[i];
        for(rg int i=1,u,v;i<n;++i) cin>>u>>v,add(u,v),add(v,u);
        dfs1(1),dfs2(1,1),build(1,1,n);
        cout<<dfs(tree[1].id,1)<<'\n';
	}
}

signed main()
{
  	#ifndef ONLINE_JUDGE
  	freopen("awa.in","r",stdin);
  	freopen("awa.out","w",stdout);
  	#endif
    return awa::qwq(),0;
}
```
