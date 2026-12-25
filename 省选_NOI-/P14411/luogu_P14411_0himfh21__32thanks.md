依旧巨长题面。

原来是板子题啊。欸我怎么把板子忘了让我调半天。

我们注意到城市所构成的连通块必然是一颗树，因为若内部有环，则说明有一对城市 $(x,y)$ 在原本就在同一连通块的基础上连边了一条边，这与题面矛盾，所以在任意时刻下这张图永远是一个森林。

由于两个连通块相连，相当于两颗树相连，因此原本连通块内部的城市对之间互不干扰，因此我们采用离线 $op=1$ 的操作，对其建边，将最后的森林搞下来。森林还是不太好维护，则随便选一棵树的根为最后的根，将所有树都连起来，就变成了一棵巨好维护的树了。正确性同上。

由于在树上任意点对只有一条简单路径，因此实际上没有题目中提到的有多条最短路径这个看起来那么吓人的情况。我们要对一个树上路径进行染色和查询，因此考虑树剖和线段树维护。哦对了连通性用并查集弄。

实现细节方面如果不会先去参考[模板题](https://www.luogu.com.cn/problem/P3384)。

## AC Code
```cpp
#include<bits/stdc++.h>

using namespace std;

#define int long long
#define uint unsigned long long
#define inf (LLONG_MAX>>1)

constexpr int maxn=1e5+10;
constexpr int maxm=3e5+10;

int n,q;

struct opt
{
    int o,x,y;
    opt()=default;
    opt(int o,int x,int y):o(o),x(x),y(y){}
}ops[maxm];

struct DSU
{
    int fa[maxn];
    
    void init()
    {
        for(int i=1;i<=n;++i)
        {
            fa[i]=i;
        }
    }

    int getfa(int x)
    {
        return fa[x]==x?x:fa[x]=getfa(fa[x]);
    }

    bool query(int x,int y)
    {
        return getfa(x)==getfa(y);
    }

    void join(int x,int y)
    {
        int fx=getfa(x),fy=getfa(y);
        fa[fx]=fy;
    }
}D;
vector<int> gra[maxn];

struct segTree
{
    int tree[maxn<<2];

    #define pl (p<<1)
    #define pr (p<<1|1)
    #define mid ((l+r)>>1)

    //a_i -> i->fa[i] 

    void pushup(int p)
    {
        tree[p]=tree[pl]+tree[pr];
    }

    void pushdn(int p)
    {
        if(!tree[p])
        {
            tree[pl]=0;
            tree[pr]=0;
        }
    }

    void build(int p,int l,int r)
    {
        if(l==r)
        {
            if(l==1) tree[p]=0;
            else tree[p]=1;
            return;
        }
        build(pl,l,mid);
        build(pr,mid+1,r);
        pushup(p);
    }

    void updt(int p,int l,int r,int ul,int ur)
    {
        if(!tree[p]) return;
        if(ul<=l&&r<=ur)
        {
            tree[p]=0;
            return;
        }
        pushdn(p);
        if(ul<=mid) updt(pl,l,mid,ul,ur);
        if(mid<ur) updt(pr,mid+1,r,ul,ur);
        pushup(p);
    }

    int query(int p,int l,int r,int ql,int qr)
    {
        if(!tree[p]) return 0;
        if(ql<=l&&r<=qr)
        {
            return tree[p];
        }
        pushdn(p);
        int ret=0;
        if(ql<=mid) ret+=query(pl,l,mid,ql,qr);
        if(mid<qr) ret+=query(pr,mid+1,r,ql,qr);
        return ret;
    }
}T;

int fa[maxn];
int dep[maxn];
int top[maxn];
int dfn[maxn];
int siz[maxn];
int son[maxn];
bool isvirtual[maxn];
int tick=0;

void dfs1(int u,int p)
{
    siz[u]=1;
    fa[u]=p;
    dep[u]=dep[p]+1;
    for(int v:gra[u])
    {
        if(v==p) continue;
        dfs1(v,u);
        siz[u]+=siz[v];
        if(siz[son[u]]<siz[v])
        {
            son[u]=v;
        }
    }
}

void dfs2(int u,int h)
{
    dfn[u]=++tick;
    top[u]=h;
    if(son[u]) dfs2(son[u],h);
    for(int v:gra[u])
    {
        if(v==fa[u]||v==son[u]) continue;
        dfs2(v,v);
    }
}

void updtpath(int x,int y)
{
    while(top[x]!=top[y])
    {
        if(dep[top[x]]<dep[top[y]]) swap(x,y);

        T.updt(1,1,n,dfn[top[x]],dfn[x]);
        x=fa[top[x]];
    }
    if(dep[x]<dep[y]) swap(x,y);
    if(x==y) return;
    T.updt(1,1,n,dfn[y]+1,dfn[x]);
}

int querypath(int x,int y)
{
    int ret=0;
    while(top[x]!=top[y])
    {
        if(dep[top[x]]<dep[top[y]]) swap(x,y);

        ret+=T.query(1,1,n,dfn[top[x]],dfn[x]);
        x=fa[top[x]];
    }
    if(dep[x]<dep[y]) swap(x,y);
    if(x==y) return ret;
    ret+=T.query(1,1,n,dfn[y]+1,dfn[x]);
    return ret;
}

signed main()
{
    scanf("%lld%lld",&n,&q);
    D.init();
    for(int i=1;i<=q;++i)
    {
        int op,x,y;
        scanf("%lld%lld%lld",&op,&x,&y);
        ops[i]={op,x,y};
        if(op==1&&!D.query(x,y))
        {
            D.join(x,y);
            gra[x].emplace_back(y);
            gra[y].emplace_back(x);
        }
    }
    for(int i=1;i<=n;++i)
    {
        if(!D.query(1,i))
        {
            int x=D.getfa(i);
            D.join(1,i);
            gra[x].emplace_back(1);
            gra[1].emplace_back(x);
            isvirtual[x]=1;
        }
    }

    dfs1(1,0);
    dfs2(1,1);
    D.init();
    T.build(1,1,n);
    for(int i=1;i<=n;++i)
    {
        if(isvirtual[i])
        {
            T.updt(1,1,n,dfn[i],dfn[i]);
        }
    }

    for(int i=1;i<=q;++i)
    {
        auto [op,x,y]=ops[i];
        if(op==1)
        {
            if(!D.query(x,y))
            {
                D.join(x,y);
            }
            else
            {
                updtpath(x,y);
            }
        }
        else if(op==2)
        {
            if(!D.query(x,y))
            {
                printf("-1\n");
            }
            else
            {
                int ans=querypath(x,y);
                printf("%lld\n",ans);
            }
        }

    }

    return 0;
}
```
老大，我们 NOIP 考前写这种题真能拿 1= 吗？
