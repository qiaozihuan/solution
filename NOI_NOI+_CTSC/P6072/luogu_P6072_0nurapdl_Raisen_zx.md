这是一份 $O(n\log n \log W)$ 的做法的奇怪实现，纯靠 0/1Trie 合并与 dsu on tree。

定 1 号点为根，对于两条不交路径，我们可以化成一个点子树内的路径和子树外的路径。

对于子树内的我们考虑 dsu on tree，每次背包式的合并。

对于子树外部的，我们考虑找一条异或值最大的路径 $(x,y)$，此时只有 $(1,x)$ 与 $(1,y)$ 的点不会把这条路径加入答案，对这些点打上标记， 深搜时对于有标记的儿子计算答案。

然后我们惊奇地发现：只有一个点会有两个打标记的儿子（其实废话），除了这个点要复制一棵 0/1Trie 对两个儿子分讨以外，其他的点只需要把除了打标记的儿子以外的子树加入后下传到仅有的一个儿子那里，所以可持久化直接就不需要了。

```cpp
#include<cstdio>
#include<cctype>
#include<algorithm>
#define ls(p) tr[(p)].son[0]
#define rs(p) tr[(p)].son[1]
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
using namespace std;
typedef long long ll;
char buf[1<<20],*p1=buf,*p2=buf;
template<typename type>
inline void read(type &x)
{
    x=0;bool flag=0;char ch=gc();
    while(!isdigit(ch)) flag=ch=='-',ch=gc();
    while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=gc();
    flag?x=-x:0;
}
const int MAXN=3e4+100;
int n,head[MAXN],rt[MAXN],son[MAXN],siz[MAXN],fa[MAXN],idx,cnte,dfn[MAXN],pdfn;
ll pre[MAXN],in[MAXN],out[MAXN];
int dfnx[MAXN],tmpo,x,y,stk[10],tail;
ll ans;
struct Edge
{
    int to,nxt;
	ll val;
}e[MAXN<<1];
struct Trie
{
    int son[2],ed;
}tr[MAXN*80];
bool vis[MAXN];
inline void link(int u,int v,ll w)
{
    e[++cnte]={v,head[u],w};
    head[u]=cnte;
}
void dfs1(int u,int fth)
{
    fa[u]=fth,siz[u]=1;
    for(int i=head[u],v;i;i=e[i].nxt)
    {
        v=e[i].to;
        if(v==fth) continue;
        pre[v]=pre[u]^e[i].val;
        dfs1(v,u);
        siz[u]+=siz[v];
        if(siz[v]>siz[son[u]]) son[u]=v;
        
    }
}
inline void insert(int p,ll v)
{
    int tmp=p;
    p=rt[p];
    for(ll i=32;i>=0;--i)
    {
        ll d=(v>>i)&1;
        if(!tr[p].son[d]) tr[p].son[d]=++idx;
        p=tr[p].son[d];
    }
    tr[p].ed=tmp;
}
inline ll find(int p,ll v)
{
    ll res=0;
    for(ll i=32ll;i>=0ll;--i)
    {
        int d=(v>>i)&1ll;
        if(tr[p].son[d^1]) d^=1;
        p=tr[p].son[d];
        res|=(1ll*d)<<i;
    }
    return v^res;
}
inline int find_id(int p,ll v)
{
    for(ll i=32;i>=0;--i)
    {
        int d=(v>>i)&1;
        if(tr[p].son[d^1]) d^=1;
        p=tr[p].son[d];
    }
    return tr[p].ed;
}
int merge(int u,int v)
{
    if(!u||!v) return u|v;
    ls(u)=merge(ls(u),ls(v));
    rs(u)=merge(rs(u),rs(v));
    return u;
}
void calc(int u)
{
    dfnx[++pdfn]=u;
    dfn[u]=pdfn;
    if(son[u]) calc(son[u]);
    for(int i=head[u],v;i;i=e[i].nxt)
    {
        v=e[i].to;
        if(v!=son[u]&&v!=fa[u]) calc(v);
    }
}
void dfs2(int u)
{
    rt[u]=++idx;
    insert(u,pre[u]);
    if(son[u])
    {
        dfs2(son[u]);
        in[u]=max(in[son[u]],find(rt[son[u]],pre[u]));
        rt[u]=merge(rt[u],rt[son[u]]);
    }
    for(int i=head[u],v;i;i=e[i].nxt)
    {
        v=e[i].to;
        if(v==fa[u]||v==son[u]) continue;
        dfs2(v);
        in[u]=max(in[u],in[v]);
        for(int j=dfn[v];j<=dfn[v]+siz[v]-1;++j)
        {
            int k=dfnx[j];
            in[u]=max(in[u],find(rt[u],pre[k]));
        }
        rt[u]=merge(rt[u],rt[v]);
    }
}
inline void bj(int u)
{
    while(u) vis[u]=1,u=fa[u];
}
void copy(int x,int &y)
{
    y=++idx;
    if(ls(x)) copy(ls(x),ls(y));
    if(rs(y)) copy(rs(x),rs(y));
}
void solve(int u)
{
    tail=0;
    if(!vis[u]) return;
    ll tmp=out[u];
    if(u!=1)
    {
        tmp=max(tmp,find(rt[u],pre[u]));
    }
    insert(u,pre[u]);
    for(int i=head[u],v;i;i=e[i].nxt)
    {
        v=e[i].to;
        if(v==fa[u]) continue;
        else if(vis[v])
        {
            stk[++tail]=v;
        }
        else{
            for(int j=dfn[v],k;j<=dfn[v]+siz[v]-1;++j)
            {
                k=dfnx[j];
                tmp=max(tmp,find(rt[u],pre[k]));
            }
            rt[u]=merge(rt[u],rt[v]);
        }
    }
    if(tail==1)
    {
        rt[stk[1]]=rt[u];
        out[stk[1]]=tmp;
        solve(stk[1]);
    }
    if(tail==2)
    {
        int tmp1=rt[stk[1]],tmp2=rt[stk[2]];
        out[stk[1]]=tmp,out[stk[2]]=tmp;
        for(int i=1;i<=2;++i)
        {
            int t=stk[3-i];
            for(int j=dfn[t],k;j<=dfn[t]+siz[t]-1;++j)
            {
                k=dfnx[j];
                out[stk[i]]=max(out[stk[i]],find(rt[u],pre[k]));
            }
        }
        rt[stk[1]]=rt[u];
        copy(rt[stk[1]],rt[stk[2]]);
        rt[stk[1]]=merge(rt[stk[1]],tmp2);
        rt[stk[2]]=merge(rt[stk[2]],tmp1);
        solve(stk[1]);
        solve(stk[2]);
    }
}
int main()
{
    read(n);
    for(int i=1,a,b,w;i<n;++i)
    {
        read(a),read(b),read(w);
        link(a,b,w),link(b,a,w);
    }
    dfs1(1,0);
    calc(1);
    dfs2(1);
    for(int i=1;i<=n;++i)
    {
        int tmp=find(rt[1],pre[i]);
        if(tmp>tmpo) tmpo=tmp,x=i,y=find_id(rt[1],pre[i]);
    }
    bj(x),bj(y);
    for(int i=2;i<=n;++i) if(!vis[i]) out[i]=tmpo;
    rt[1]=++idx;
    solve(1);
    for(int i=2;i<=n;++i) ans=max(ans,in[i]+out[i]);
    printf("%lld\n",ans);
    return 0;
}
```
