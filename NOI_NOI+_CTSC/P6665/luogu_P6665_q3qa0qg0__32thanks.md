题意不讲。

注意到这是一个很奇怪的取石子游戏。每一棵树都对应一个石子堆。

我们运用 Nim 游戏的相关性质，可以想到博弈论。

基于博弈论，这个游戏是一个公平组合游戏，我们利用 $SG$ 函数来解决这个问题。约定以 $x$ 为根的树（或子树）所对应的 $SG$ 函数值为 $SG(x)$。同时，我们对以 $x$ 为根的树进行游戏时，也会用 $x$ 来指代这个游戏。$H$ 表示游戏全局（即给定的整个森林）。

显然，各棵树之间是相互独立的，即每一次只能取一棵树进行操作而不影响其他。因此 $SG(H)= \bigoplus_{x \in roots} SG(x)$。当 Alice 有必胜策略时，当且仅当 $SG(H) \neq 0$。

对于 $x$ 内部，我们会有 **删除 $x$ 本身** 和 **删除以 $x$ 为一端的链**  两种操作。而显然，我们每次操作都会得到一个残局 $v$。则 $x$ 后续可能得到的 $SG$ 函数集合 $S_x=\{SG(v)\}$，则由博弈论相关知识，得 $SG(x)=\operatorname{mex}(S_x)$。同时，$SG(\varnothing)=0$。

考虑怎么得到并维护 $S_x$。首先我们分讨两种操作：
- 删除 $x$ 根节点本身。这很简单，因为删除后我们会得到若干个子树 $v$ 所构成的一个游戏，$v$ 之间相互独立，则后续得到的 $SG$ 函数为 $\bigoplus SG(v)$。
- 删除 $x$ 的一条链。设这条链的另一端在以 $v$ 为根的子树内，则我们会得到两个残局：$x$ 的其他子树和 $v$ 内部的残局。仔细想，这条链也一定会经过 $v$，则对于所有在 $v$ 内部的选择方案，其也会是该残局的一部分，因此一整个 $S_v$ 都会被异或上其他子树的 $SG$ 值。因此我们需要维护一整个子树的可能的 $SG$ 值后继。

综上，仔细分析，我们需要：加值、全局异或、合并集合和查询 $\operatorname{mex}$。
因此 **01-Trie** 是最好的能被应用的数据结构。

## AC code
```cpp
#include<bits/stdc++.h>

using namespace std;

#define int long long
#define uint unsigned long long
#define inf (LLONG_MAX>>1)

constexpr int maxn=1e5+10;
constexpr int maxlg=19;

int T;
int n,m;
vector<int> gra[maxn];
vector<int> roots;
int root[maxn];
bool vis[maxn];
int SG[maxn];

int dfs1(int u,int p)
{
    int ret=min(u,p);
    vis[u]=1;
    for(int v:gra[u])
    {
        if(v==p) continue;
        ret=min(ret,dfs1(v,u));
    }
    return ret;
}

struct node
{
    int son[2];
    int tag,cnt;
}trie[maxn*21];
int tot=0;

int getnew()
{
    ++tot;
    trie[tot].son[0]=trie[tot].son[1]=0;
    trie[tot].tag=trie[tot].cnt=0;
    return tot;
}

void pushup(int u)
{
    trie[u].cnt=0;
    int l=trie[u].son[0],r=trie[u].son[1];
    if(l) trie[u].cnt+=trie[l].cnt;
    if(r) trie[u].cnt+=trie[r].cnt;
}

void pushdn(int u,int idx)
{
    if(!trie[u].tag) return;
    int &l=trie[u].son[0],&r=trie[u].son[1];
    if(trie[u].tag&(1ll<<idx)) swap(l,r);
    if(l) trie[l].tag^=trie[u].tag;
    if(r) trie[r].tag^=trie[u].tag;
    trie[u].tag=0;
}

void insrt(int &u,int val,int idx)
{
    if(!u) u=getnew();
    if(idx<0)
    {
        trie[u].cnt=1;
        return;
    }
    pushdn(u,idx);
    int c=(val>>idx)&1;
    insrt(trie[u].son[c],val,idx-1);
    pushup(u);
}

int merge(int a,int b,int idx)
{
    if(!a||!b) return a|b;
    if(idx<0) return a;
    pushdn(a,idx),pushdn(b,idx);
    trie[a].son[0]=merge(trie[a].son[0],trie[b].son[0],idx-1);
    trie[a].son[1]=merge(trie[a].son[1],trie[b].son[1],idx-1);
    pushup(a);
    return a;
}

int getmex(int u,int idx)
{
    if(!u) return 0;
    if(idx<0) return 0;
    pushdn(u,idx);
    int l=trie[u].son[0],r=trie[u].son[1];
    if(trie[l].cnt<(1ll<<idx))
    {
        return getmex(l,idx-1);
    }
    else
    {
        return getmex(r,idx-1)|(1ll<<idx);
    }
}

void dfs2(int u,int p)
{
    int res=0;
    for(int v:gra[u])
    {
        if(v==p) continue;
        dfs2(v,u);
        res^=SG[v];
    }

    for(int v:gra[u])
    {
        if(v==p) continue;
        int rv=root[v];
        trie[rv].tag^=res^SG[v];
        root[u]=merge(root[u],root[v],maxlg);
    }

    insrt(root[u],res,maxlg);
    SG[u]=getmex(root[u],maxlg);

}

void solve()
{
    scanf("%lld%lld",&n,&m);
    for(int i=1;i<=n;++i) gra[i].clear(),vis[i]=0,SG[i]=0,root[i]=0;
    roots.clear();
    for(int i=1;i<=tot;++i)
    {
        trie[i].cnt=trie[i].tag=0;
        trie[i].son[0]=trie[i].son[1]=0;
    }
    tot=0;
    getnew();
    for(int i=1;i<=m;++i)
    {
        int u,v;
        scanf("%lld%lld",&u,&v);
        gra[u].emplace_back(v);
        gra[v].emplace_back(u);
    }
    for(int i=1;i<=n;++i)
    {
        if(vis[i]) continue;
        int rt=dfs1(i,1145141919810);
        roots.emplace_back(rt);
    }
    int ans=0;
    for(int i:roots)
    {
        dfs2(i,0);
        ans^=SG[i];
        //printf("%lld ",SG[i]);
    }
    if(ans) printf("Alice\n");
    else printf("Bob\n");
}

signed main()
{
    //freopen("game.out","w",stdout);
    scanf("%lld",&T);
    while(T--)
    {
        solve();
    }
    return 0;
}
```
