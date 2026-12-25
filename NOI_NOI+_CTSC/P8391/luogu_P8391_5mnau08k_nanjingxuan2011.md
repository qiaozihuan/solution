本题题意显然这里不做赘述。

## 解法

首先正向考虑不好贪心，正难则反，考虑 $i,j$ 满足 $r_j \in [l_i,r_i]$ 的条件时能从 $i$ 跳到 $j$，有贪心策略优先跳到左端点靠左的线段（因为这能使接下来更容易跳到目标位置正确性显然）。明确这点后建树后重链剖分跳链查询即可，时间复杂度 $O(n \log n+q \log n)$，那么如何建树呢，我们这里需要可以先按右端点排序，查询当前遍历线段所有能够跳到的线段的左端点的最小值，这显然是一个区间最小值，所以用线段树维护即可，当然不修改查询最小用 $ST$ 表也行。

# Code

~~~cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long 
constexpr int maxn=1e5+10;
int n,q,l[maxn],r[maxn];
vector<tuple<int,int,int>> seg;
struct seg_ment
{
#define lc (p<<1)
#define rc (p<<1|1)
#define mid (l+(r-l>>1))
    int mn[maxn<<2],id[maxn<<2];
    void push_up(int p)
    {
        if(mn[lc]>mn[rc]) id[p]=id[rc];
        else id[p]=id[lc];
        mn[p]=min(mn[lc],mn[rc]);
    }
    void build(int p=1,int l=1,int r=n)
    {
        if(l==r)
        {
            mn[p]=get<1>(seg[l]);
            id[p]=get<2>(seg[l]);
            return ;
        }
        build(lc,l,mid);
        build(rc,mid+1,r);
        push_up(p);
    }
    pair<int,int> qry(int nl,int nr,int p=1,int l=1,int r=n)
    {
        if(nl<=l&&r<=nr)
        {
            return {mn[p],id[p]};
        }
        pair<int,int> res={1e18,1e18};
        if(nl<=mid) res=min(res,qry(nl,nr,lc,l,mid));
        if(nr>mid) res=min(res,qry(nl,nr,rc,mid+1,r));
        return res;
    }
#undef lc
#undef rc
#undef mid
};
seg_ment tree;
vector<int> gra[maxn];
bool vis[maxn];
int siz[maxn],top[maxn],son[maxn],fa[maxn],dep[maxn],dfn[maxn],idx[maxn],tim;
void dfs1(int u,int p)
{
    dep[u]=dep[p]+1;
    fa[u]=p;
    siz[u]=1;
    vis[u]=1;
    for(auto& v:gra[u])
    {
        if(v==p) continue;
        dfs1(v,u);
        siz[u]+=siz[v];
        if(siz[son[u]]<siz[v]) son[u]=v;
    }
}
void dfs2(int u,int t)
{
    dfn[u]=++tim;
    idx[tim]=u;
    top[u]=t;
    vis[u]=1;
    if(son[u])
    {
        dfs2(son[u],t);
    }
    for(auto& v:gra[u])
    {
        if(v==fa[u]||v==son[u]) continue;
        dfs2(v,v);
    }
}
signed main()
{
    // freopen("events.in","r",stdin);
    // freopen("events.out","w",stdout);
    scanf("%lld%lld",&n,&q);
    seg.emplace_back(0,0,0);
    for(int i=1;i<=n;++i)
    {
        scanf("%lld%lld",l+i,r+i);
        seg.emplace_back(r[i],l[i],i);
    }
    sort(seg.begin(),seg.end());
    tree.build();
    for(auto& [r,l,id]:seg)
    {
        int posl=lower_bound(seg.begin()+1,seg.end(),tuple<int,int,int>(l,0,0))-seg.begin();
        int posr=lower_bound(seg.begin()+1,seg.end(),tuple<int,int,int>(r,1e18,1e18))-seg.begin()-1;
        if(posl>posr) continue;
        auto [mn,idd]=tree.qry(posl,posr);
        if(id!=idd) gra[idd].emplace_back(id);
    }
    for(int i=1;i<=n;++i)
    {
        auto [r,l,id]=seg[i];
        if(!vis[id]) dfs1(id,0);
    }
    fill(vis,vis+1+n,0);
    for(int i=1;i<=n;++i)
    {
        auto [r,l,id]=seg[i];
        if(!vis[id]) dfs2(id,id);
    }
    while(q--)
    {
        int s,t;
        scanf("%lld%lld",&s,&t);
        swap(s,t);
        if(r[t]>r[s])
        {
            printf("impossible");
        }
        else if(s==t)
        {
            printf("0");
        }
        else if(r[t]>=l[s])
        {
            printf("1");
        }
        else
        {
            int res=0;
            while(fa[top[s]]&&l[top[s]]>r[t])
            {
                res+=dep[s]-dep[fa[top[s]]];
                s=fa[top[s]];
            }
            if(l[top[s]]>r[t])
            {
                printf("impossible");
            }
            else
            {
                int ll=dfn[top[s]],rr=dfn[s],ans=0;
                while(ll<=rr)
                {
                    int mid=ll+(rr-ll>>1);
                    if(l[idx[mid]]<=r[t])
                    {
                        ans=dep[s]-dep[idx[mid]];
                        ll=mid+1;
                    }
                    else
                    {
                        rr=mid-1;
                    }
                }
                printf("%lld",res+ans+1);
            }
        }
        printf("\n");
    }
    return 0;
}
~~~
