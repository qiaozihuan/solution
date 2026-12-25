一看就会，一调就废。

---

先把链拆成向上向下的直链。

套路的，对于一条直链上的点权分别按次序加上 $k,k+1,k+2,k+3\dots$ 的问题，考虑先把所有点权减去该点深度，或者加上该点深度，转换为一条直链加上 $x$ 的问题。

套路的，对于若干个数加上 $x$ 之后的异或和，先拆位，对每一位求出进位的数量，能进位的数是值域上一段区间，这就转化为了一个数点问题，扫描线随便维护一下即可。

为了避免一些负数的神秘情况，整数可以使用无符号整型存储。

```cpp
#include<bits/stdc++.h>
#define cint const int
#define uint unsigned int
#define cuint const unsigned int
#define ll long long
#define cll const long long
#define ull unsigned long long
#define cull const unsigned long long
using namespace std;
int read()
{
    int x=0;
    bool zf=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-')zf=0;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
    {
        x=(x<<1)+(x<<3)+(ch-'0');
        ch=getchar();
    }
    return (zf?x:-x);
}
void print(cint x)
{
    if(x<10)
    {
        putchar(x+'0');
        return;
    }
    print(x/10);
    putchar(x%10+'0');
}
void princh(cint x,const char ch)
{
    print(x);
    putchar(ch);
}
cint N=2e5,Q=2e5,H=18,V=(1<<H);
int n,q,k;
uint a[N+1];
vector<int>to[N+1];
inline void add_edge(cint u,cint v)
{
    to[u].push_back(v);
    to[v].push_back(u);
}
uint ans[Q+1];
uint xsu[N+1],xsd[N+1];
uint dfn[N+1],idx[N+1],dep[N+1],f[N+1];
void dfs(cint u,cint fa)
{
    dfn[(idx[u]=++n)]=u;
    dep[u]=dep[fa]+1;
    f[u]=fa;
    for(int v:to[u])
    {
        if(v!=fa)dfs(v,u);
    }
}
struct Spare_Table{
    int lg[N+1],st[H+1][N+1];
    inline int cmin(cint x,cint y)
    {
        return (dep[x]<dep[y]?x:y);
    }
    void init()
    {
        for(int i=2;i<=n;++i)lg[i]=lg[i-1]+(i==(i&-i));
        for(int i=1;i<=n;++i)st[0][i]=dfn[i];
        for(int k=1;k<=lg[n];++k)
        {
            for(int i=1;i<=n-(1<<k)+1;++i)
            {
                st[k][i]=cmin(st[k-1][i],st[k-1][i+(1<<k-1)]);
            }
        }
    }
    inline int ask(cint l,cint r)
    {
        cint p=lg[r-l+1];
        return cmin(st[p][l],st[p][r-(1<<p)+1]);
    }
}ST;
inline int lca(cint u,cint v)
{
    return (u==v?u:f[ST.ask(min(idx[u],idx[v])+1,max(idx[u],idx[v]))]);
}
struct QRY{
    char op;
    int id;
    uint x;
};
vector<QRY>qry[N+1];
struct Binary_Index_Tree{
    int a[V+2];
    void clear()
    {
        for(int i=1;i<=V+1;++i)a[i]=0;
    }
    void add(cint x,cint y)
    {
        for(int i=x+1;i<=V+1;i+=(i&-i))a[i]+=y;
    }
    inline int ask(cint x)
    {
        int s=0;
        for(int i=x+1;i;i-=(i&-i))s+=a[i];
        return s;
    }
    inline int ask(cint l,cint r)
    {
        return ask(r)-ask(l-1);
    }
}U,D;
uint dx;
void solve(cint u)
{
    xsu[u]=((xsu[f[u]]^(a[u]-dep[u]>>k)));
    xsd[u]=((xsd[f[u]]^(a[u]+dep[u]>>k)));
    U.add((a[u]-dep[u]&dx),1);
    D.add((a[u]+dep[u]&dx),1);
    for(QRY p:qry[u])
    {
        if(p.op=='u')
        {
            ans[p.id]^=(((U.ask((dx+1-(p.x&dx)),dx)^xsu[u]^((p.x>>k)*dep[u]))&1)<<k);
        }
        else
        {
            ans[p.id]^=(((D.ask((dx+1-(p.x&dx)),dx)^xsd[u]^((p.x>>k)*dep[u]))&1)<<k);
        }
    }
    for(int v:to[u])if(v!=f[u])solve(v);
    U.add((a[u]-dep[u]&dx),-1);
    D.add((a[u]+dep[u]&dx),-1);
}
void SOLVE(cint K)
{
    k=K;
    U.clear();
    D.clear();
    dx=(1<<k)-1;
    solve(1);
}
int main()
{
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    n=read();
    q=read();
    for(int i=1;i<=n;++i)a[i]=read();
    for(int i=1;i<n;++i)add_edge(read(),read());
    n=0;
    dfs(1,0);
    ST.init();
    for(int i=1;i<=q;++i)
    {
        cint u=read(),v=read();
        cint c=lca(u,v);
        qry[u].push_back(QRY{'u',i,dep[u]});
        qry[f[c]].push_back(QRY{'u',i,dep[u]});
        qry[v].push_back(QRY{'d',i,dep[u]-(dep[c]<<1)});
        qry[c].push_back(QRY{'d',i,dep[u]-(dep[c]<<1)});
    }
    for(int i=0;i<=H;++i)SOLVE(i);
    for(int i=1;i<=q;++i)
    {
        princh(ans[i],'\n');
    }
    return 0;
}
