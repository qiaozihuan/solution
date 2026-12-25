提供一个题解中还没有出现过的做法。   
这个做法可以做到在线 $O((n+q)\log n)$。   
考虑使用 dfn 序求 $u$ 和 $v$ 的 $\operatorname{lca}$ 的过程。   
我们每次是拿出 $u,v$ 的 dfn 然后询问区间除去左端点的深度最小值对应的点的父亲就是 $\operatorname{lca}$。  
因为要除去左端点，所以直接做不是很方便，考虑把 $z$ 在 $i$ 左侧，右侧，以及 $z=i$ 分开讨论。  
首先 $z=i$ 的情况是好处理的。  
先来考虑 dfn 序中 $z$ 在 $i$ 右侧的情况。  
我们考虑对 $z$ 进行扫描线然后维护 $\operatorname{depth}(\operatorname{lca}(z,i))^k$ 的值。  
初始因为没有值在 $z$ 左侧，所以全是 $0$。  
那么每次 $z$ 增加的时候就会把 dfn 序上 $z$ 的前一个位置的值单点改，然后在对全局进行一次对 $z$ 父亲的 $\operatorname{checkmin}$ 操作。  
询问就是直接找到 $z$ 进行区间的某种权值的和即可。  
$z$ 在 $i$ 左侧的情况基本类似，略去不讲。  
那么我相当于要支持单点改，全局 $\operatorname{checkmin}$，区间 $k$ 次幂之和，这个直接吉司机线段树即可维护。  
然后如果需要在线的话，直接使用持久化线段树即可。  
:::info[关于为什么直接持久化复杂度是对的。]  
你注意到我们的修改操作一定是不会跳版本的，所以查询之前的预处理部分肯定是对的。  
而对于吉司机线段树的查询是严格的。  
所以是对的。  
:::
:::info[离线版本的代码]
```cpp
#include<bits/stdc++.h>
#define ls(u) (u<<1)
#define rs(u) (u<<1|1)
#define int long long
using namespace std;

static constexpr const int Mod=998244353;
int Pow(int a,int b)
{
    int ans=1;
    while(b)
    {
        if(b&1)
            (ans*=a)%=Mod;
        (a*=a)%=Mod;
        b>>=1;
    }
    return ans;
}
int n,m,k,ans[50001],pw[50001],dep[50001],dfn[50001],siz[50001],which[50001],cntdfn,l[200001],r[200001],Max[200001],Sec[200001],itag[200001],tag[200001],cnt[200001],sum[200001];
vector<int>Map[50001];
vector<array<int,3>>q[50001];

void pushup(int u)
{
    Max[u]=max(Max[ls(u)],Max[rs(u)]);
    Sec[u]=max(Sec[ls(u)],Sec[rs(u)]);
    cnt[u]=0;
    if(Max[u]==Max[ls(u)])
        cnt[u]+=cnt[ls(u)];
    else
        Sec[u]=max(Sec[u],Max[ls(u)]);
    if(Max[u]==Max[rs(u)])
        cnt[u]+=cnt[rs(u)];
    else
        Sec[u]=max(Sec[u],Max[rs(u)]);
    sum[u]=(sum[ls(u)]+sum[rs(u)])%Mod;
}

void pushdown(int u);

void checkmin(int u,int v)
{
    if(v>=Max[u])
        return;
    if(v>Sec[u])
    {
        sum[u]=(sum[u]+Mod-cnt[u]*(pw[Max[u]]+Mod-pw[v])%Mod)%Mod;
        Max[u]=v;
        itag[u]=1;
        tag[u]=v;
        return;
    }
    pushdown(u);
    checkmin(ls(u),v);
    checkmin(rs(u),v);
    pushup(u);
}

void pushdown(int u)
{
    if(itag[u])
        checkmin(ls(u),tag[u]),
        checkmin(rs(u),tag[u]);
    itag[u]=0;
}

void assign(int u,int x,int v)
{
    if(x<l[u]||x>r[u])
        return;
    if(l[u]==r[u])
    {
        Max[u]=v;
        Sec[u]=-1e9;
        sum[u]=pw[v];
        cnt[u]=1;
        itag[u]=0;
        return;
    }
    pushdown(u);
    assign(ls(u),x,v);
    assign(rs(u),x,v);
    pushup(u);
}

int query(int u,int l_,int r_)
{
    if(l_>r_||l[u]>r_||l_>r[u])
        return 0;
    if(l_<=l[u]&&r[u]<=r_)
        return sum[u];
    pushdown(u);
    return(query(ls(u),l_,r_)+query(rs(u),l_,r_))%Mod;
}

void dfs(int u,int f)
{
    dfn[u]=++cntdfn;
    which[cntdfn]=u;
    siz[u]=1;
    for(int v:Map[u])
        if(v!=f)
            dep[v]=dep[u]+1,
            dfs(v,u),
            siz[u]+=siz[v];
}

void build(int u,int l_,int r_)
{
    itag[u]=0;
    l[u]=l_;
    r[u]=r_;
    if(l_==r_)
    {
        Max[u]=sum[u]=0;
        cnt[u]=1;
        Sec[u]=-1e9;
        return;
    }
    int mid=l_+r_>>1;
    build(ls(u),l_,mid);
    build(rs(u),mid+1,r_);
    pushup(u);
}

signed main()
{
    ios::sync_with_stdio(false),cin.tie(0);
    cin>>n>>m>>k;
    for(int i=1;i<=n;i++)
        pw[i]=Pow(i,k);
    for(int i=1;i<n;i++)
    {
        int u=i+1,v;
        cin>>v;
        Map[u].push_back(v);
        Map[v].push_back(u);
    }
    dfs(1,0);
    for(int i=1;i<=m;i++)
    {
        int l=1,r,z;
        cin>>r>>z;
        if(l<=z&&z<=r)
            ans[i]=pw[dep[z]+1];
        q[z].push_back({l,r,i});
    }
    build(1,1,n);
    for(int i=1;i<=n;i++)
    {
        if(i>1)
            assign(1,which[i-1],dep[which[i]]);
        checkmin(1,dep[which[i]]);
        for(auto&[l,r,x]:q[which[i]])
            ans[x]=(ans[x]+query(1,l,r))%Mod;
    }
    build(1,1,n);
    for(int i=n;i>=1;i--)
    {
        assign(1,which[i],dep[which[i]]);
        checkmin(1,dep[which[i]]);
        if(i>1)
            for(auto&[l,r,x]:q[which[i-1]])
                ans[x]=(ans[x]+query(1,l,r))%Mod;
    }
    for(int i=1;i<=m;i++)
        cout<<ans[i]<<"\n";
}
```
:::
