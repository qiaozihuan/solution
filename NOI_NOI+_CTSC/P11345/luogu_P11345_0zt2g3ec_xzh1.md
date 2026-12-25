我们拆贡献，转化为算每条边要被算几次，然后树上启发式合并。但是我们发现直接算区间在子树内与在子树外的是难算的，所以不妨计算子树内的连续区间以及子树外的连续区间，再用总的减掉。具体来说，树上启发式合并的时候我们用 set 来维护以某个节点为根的子树中的连续区间以及其长度（存长度是因为代码比较好写）。然后在加点的时候分讨是否已经存在左边区间和右边区间。

其他就是树上启发式合并板子了。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define pll pair<ll,ll>
#define pil pair<int,ll>
#define pii pair<int,int>
#define F first
#define S second
using namespace std;
constexpr int N=2.5e5+5;
constexpr ll mod=1e9+7;
int n,siz[N],son[N];ll sub[N],out[N],ans;
vector<pil> G[N];set<pair<pii,ll>> s[N];
ll cnt(ll n){return (n*(n+1)/2)%mod;}

void add(int u,int v){
    int l,r; bool flgl=false,flgr=false;
    auto R=s[u].lower_bound({{v,0},0}),L=R;
    pair<pii,ll> lft,rht;
    if(L!=s[u].begin()) lft=*--L,l=lft.F.S,flgl=(lft.F.S+1==v); else l=0;
    if(R!=s[u].end()) rht=*R,r=rht.F.F,flgr=(rht.F.F-1==v); else r=n+1;
    out[u]+=cnt(v-l-1)+cnt(r-v-1)-cnt(r-l-1);
    int curl,curr,curlen;
    if(flgl && flgr)
        sub[u]-=cnt(lft.S)+cnt(rht.S),
        curl=lft.F.F,curr=rht.F.S,
        s[u].erase(L),s[u].erase(R);
    else if(flgl)
        sub[u]-=cnt(lft.S),
        curl=lft.F.F,curr=v,
        s[u].erase(L);
    else if(flgr)
        sub[u]-=cnt(rht.S),
        curl=v,curr=rht.F.S,
        s[u].erase(R);
    else
        curl=curr=v;
    curlen=curr-curl+1;
    sub[u]+=cnt(curlen);
    s[u].insert({{curl,curr},curlen});
    return;
}

void dfs1(int u,int fa){
    siz[u]=1;
    for(auto[v,w]:G[u]) if(v!=fa){
        dfs1(v,u),siz[u]+=siz[v];
        if(siz[v]>siz[son[u]])
            son[u]=v;
    }
    return;
}

void dfs2(int u,int fa,int k){
    for(auto[v,w]:G[u])
        if(v!=fa) dfs2(v,u,w);
    if(son[u])
        s[u]=move(s[son[u]]),sub[u]=sub[son[u]],out[u]=out[son[u]];
    else
        sub[u]=0,out[u]=cnt(n);
    for(auto[v,w]:G[u]) if(v!=fa && v!=son[u]){
        for(auto &i:s[v])
            for(int j=i.F.F;j<=i.F.S;j++)
                add(u,j);
        s[v].clear();
    }
    add(u,u),(ans+=k*(cnt(n)-sub[u]-out[u])%mod)%=mod;
    return;
}

int maintenance_costs_sum(vector<int> U,vector<int> V,vector<int> W){
    n=U.size()+1;
    for(int i=0;i<n-1;i++)
        U[i]++,V[i]++;
    for(int i=0;i<n-1;i++)
        G[U[i]].push_back({V[i],W[i]}),G[V[i]].push_back({U[i],W[i]});
    dfs1(1,0),dfs2(1,0,0);
    (ans+=mod)%=mod;
    return (int)ans;
}
