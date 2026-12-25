公式化分块题。

---

把第一棵树变成欧拉序，转为区间带权加树链求和。

把询问差分成直链求和。

散块是平凡的 $O(q\sqrt{n})$ 次子树加 $O(q)$ 次单点求值。

对于整块，对每条直链求出每个块加 $1$ 分别会让这条直链加几，修改时直接在每块上打 $tag$，查询时枚举每个块求贡献加起来即可。

逐块处理即可空间线性。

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
namespace FastIO
{
    const int BUF_SIZE=1<<20;
    char in_buf[BUF_SIZE],out_buf[BUF_SIZE];
    char* in_ptr=in_buf+BUF_SIZE;
    char* out_ptr=out_buf;
    char get_char()
    {
        if(in_ptr==in_buf+BUF_SIZE)
        {
            in_ptr=in_buf;
            fread(in_buf,1,BUF_SIZE,stdin);
        }
        return *in_ptr++;
    }
    void put_char(char c)
    {
        if(out_ptr==out_buf+BUF_SIZE)
        {
            fwrite(out_buf,1,BUF_SIZE,stdout);
            out_ptr=out_buf;
        }
        *out_ptr++=c;
    }
    struct Flusher
    {
        ~Flusher()
        {
            if(out_ptr!=out_buf)
            {
                fwrite(out_buf,1,out_ptr-out_buf,stdout);
            }
        }
    } flusher;
}
#define getchar FastIO::get_char
#define putchar FastIO::put_char
inline ull read()
{
    ull x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
    {
        x=(x<<1)+(x<<3)+(ch^48);
        ch=getchar();
    }
    return x;
}
void print(cull x)
{
    if(x==0)
    {
        putchar('0');
        return;
    }
    char buf[20];
    int len=0;
    ull y=x;
    while(y)
    {
        buf[len++]=(y%10)+'0';
        y/=10;
    }
    while(len--)
    {
        putchar(buf[len]);
    }
}
inline void princh(cull x,const char ch)
{
    print(x);
    putchar(ch);
}
cint N=2e5+1,Q=2e5,B=630,LGN=17;
int n,q;
ull a[N+1];
int eu[N],ev[N];
int qu[Q+1],qv[Q+1],mc[Q+1],fc[Q+1],qc[Q+1];
ull qk[Q+1];
vector<int>to[N+1];
inline void add_edge(cint u,cint v)
{
    to[u].push_back(v);
    to[v].push_back(u);
}
int tot,bkt[N<<1|1],dfn[N+1],bl[N+1],L[N+1],R[N+1],idx[N+1],dep[N+1],f[N+1];
ull val[N<<1|1];
int rl[N<<1|1],rr[N<<1|1];
void dfs1(cint u,cint fa)
{
    if(!fa)n=tot=0;
    f[u]=fa;
    dep[u]=dep[fa]+1;
    dfn[L[u]=idx[u]=++n]=u;
    bkt[bl[u]=++tot]=u;
    val[tot]=1;
    for(int v:to[u])if(v!=fa)dfs1(v,u);
    bkt[++tot]=u;
    val[tot]=-1;
    R[u]=n;
}
void dfs2(cint u,cint fa)
{
    if(!fa)n=0;
    f[u]=fa;
    dep[u]=dep[fa]+1;
    dfn[L[u]=idx[u]=++n]=u;
    for(int v:to[u])if(v!=fa)dfs2(v,u);
    R[u]=n;
}
struct Spare_Table{
    int st[LGN+1][N+1];
    inline int cmin(cint u,cint v)
    {
        return (dep[u]<dep[v]?u:v);
    }
    void init()
    {
        for(int i=1;i<=n;++i)st[0][i]=f[dfn[i]];
        for(int k=1;k<=__lg(n);++k)
        {
            for(int i=1;i<=n-(1<<k)+1;++i)
            {
                st[k][i]=cmin(st[k-1][i],st[k-1][i+(1<<k-1)]);
            }
        }
    }
    inline int ask(cint l,cint r)
    {
        cint p=__lg(r-l+1);
        return cmin(st[p][l],st[p][r-(1<<p)+1]);
    }
}ST;
inline int lca(cint u,cint v)
{
    return (u==v?u:ST.ask(min(idx[u],idx[v])+1,max(idx[u],idx[v])));
}
int tl[N<<1|1];
ull s[N+1],tag;
ull ans[Q+1];
void solve(cint l,cint r)
{
    for(int i=1;i<=n;++i)s[i]=0;
    for(int i=l;i<=r;++i)s[bkt[i]]+=val[i];
    for(int i=1;i<=n;++i)
    {
        cint u=dfn[i];
        s[u]+=s[f[u]];
    }
    tag=0;
    for(int i=1;i<=q;++i)
    {
        if(bl[qu[i]]>=r)tag+=qk[i];
        if(bl[qv[i]]>=r)tag+=qk[i];
        if(bl[mc[i]]>=r)tag-=qk[i];
        if(bl[fc[i]]>=r)tag-=qk[i];
        ans[i]+=(s[qu[i]]+s[qv[i]]-s[qc[i]]-s[f[qc[i]]])*tag;
    }
}
struct Block{
    static cint B=400,M=(N+B-1)/B+1;
    int m,block[N+1],L[M+1],R[M+1];
    ull a[N+1],sum[M+1];
    void init()
    {
        m=(n+B-1)/B;
        for(int i=1;i<=m;++i)
        {
            L[i]=R[i-1]+1;
            R[i]=min(n,R[i-1]+B);
            for(int p=L[i];p<=R[i];++p)
            {
                block[p]=i;
                a[p]=s[dfn[p]]-s[dfn[p+1]];
                sum[i]+=a[p];
            }
        }
    }
    inline void add(cint l,cint r,cull x)
    {
        add(r,x);
        add(l-1,-x);
    }
    inline void add(cint x,cull y)
    {
        a[x]+=y;
        sum[block[x]]+=y;
    }
    inline ull ask(cint x)
    {
        if(x==0)return 0;
        ull ans=0;
        for(int i=R[block[x]];i>=x;--i)ans+=a[i];
        for(int i=block[x]+1;i<=m;++i)ans+=sum[i];
        return ans;
    }
}A;
void add(cint u,cull x)
{
    cint r=bl[u],l=tl[r]+1;
    for(int i=l;i<=r;++i)A.add(rl[i],rr[i],x*val[i]);
}
int main()
{
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    n=read();
    q=read();
    for(int i=1;i<=n;++i)a[i]=read();
    for(int i=1;i<n;++i)add_edge(read(),read());
    for(int i=1;i<n;++i)eu[i]=read(),ev[i]=read();
    dfs1(1,0);
    ST.init();
    for(int i=1;i<=q;++i)
    {
        qu[i]=read(),qv[i]=read();
        qk[i]=read();
        mc[i]=lca(qu[i],qv[i]);
        fc[i]=f[mc[i]];
    }
    for(int i=1;i<=n;++i)to[i].clear();
    for(int i=1;i<n;++i)add_edge(eu[i],ev[i]);
    dfs2(1,0);
    for(int i=1;i<=(n<<1);++i)rl[i]=L[bkt[i]],rr[i]=R[bkt[i]];
    ST.init();
    for(int i=1;i<=q;++i)qc[i]=lca(qu[i],qv[i]);
    for(int l=1,r=B;l<=(n<<1);l=r+1,r=min((n<<1),r+B))
    {
        tl[r]=r;
        solve(l,r);
    }
    for(int i=1;i<=(n<<1);++i)if(!tl[i])tl[i]=tl[i-1];
    for(int i=1;i<=n;++i)
    {
        cint u=dfn[i];
        s[u]=s[f[u]]+a[u];
    }
    A.init();
    for(int i=1;i<=q;++i)
    {
        add(qu[i],qk[i]);
        add(qv[i],qk[i]);
        add(mc[i],-qk[i]);
        add(fc[i],-qk[i]);
        ans[i]+=A.ask(idx[qu[i]])+A.ask(idx[qv[i]])-A.ask(idx[qc[i]])-A.ask(idx[f[qc[i]]]);
        princh(ans[i],'\n');
    }
    return 0;
}
```
