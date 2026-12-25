此题是树上路径问题，而且似乎是强于【模板】点分治的，所以这个题十有八九得用点分治。

考虑怎么在确定以某个点 $rt$ 作为当前根的时候，统计这个答案。

假设合法的树上路径的两端是 $u,v$，且 $u,v$ 在当前 $rt$ 的子树内，那就需要满足 $u,v$ 不在 $rt$ 同一个儿子的子树内。

如果没有 $u,v$ 不在 $rt$ 同一儿子子树的条件，那这个问题就相当于插入一个数 $x$，查询 $\geq y$ 的最小数。但如果有这个条件，那就需要维护 $\geq y$ 的最小数，以及 $\geq y$ 的不同色次小数。

这个树状数组维护，复杂度 $\Theta(n\log^2 n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=2e5+5;
int n,V,a[N],b[N],vis[N],siz[N],rt,mn,rs=1e18;
vector<int>e[N];
int mna[N],sb[N],col[N];
struct node{
    int a,b,c;
    bool operator<(node x)const{
        return a>x.a;
    }
};
vector<node>st;
void init(int u,int fa){
    st.push_back({mna[u],sb[u],col[u]});
    siz[u]=1;
    int mx=1;
    for (auto v:e[u]){
        if (v==fa||vis[v])
            continue;
        col[v]=col[u];
        mna[v]=min(mna[u],a[v]);
        sb[v]=sb[u]+b[v];
        init(v,u);
        siz[u]+=siz[v];
    }
}
void findrt(int u,int fa,int sum){
    int mx=0;
    for (auto v:e[u]){
        if (v==fa||vis[v])
            continue;
        findrt(v,u,sum);
        mx=max(mx,siz[v]);
    }
    mx=max(mx,sum-siz[u]);
    if (mx<mn)
        rt=u,mn=mx;
}
int m,tb[N];
namespace BIT{
    #define lb (x&-x)
    pii tmn[N],tmn2[N];
    vector<int>pos;
    void add(int x,pii k){
        for (;x;x-=lb){
            pos.push_back(x);
            if (tmn[x].fr>k.fr){
                if (tmn[x].sc!=k.sc)
                    tmn2[x]=tmn[x];
                tmn[x]=k;
            }
            else if (tmn2[x].fr>k.fr)
                if (tmn[x].sc!=k.sc)
                    tmn2[x]=k;
        }
    }
    pair<pii,pii> query(int x){
        pii mn={1e18,0},mn2={1e18,-1};
        for (;x<=m;x+=lb){
            if (mn.fr>tmn[x].fr){
                if (mn.sc!=tmn[x].sc)
                    mn2=mn;
                mn=tmn[x];
            }
            else if (mn2.fr>tmn[x].fr)
                if (mn.sc!=tmn[x].sc)
                    mn2=tmn[x];
            if (mn2.fr>tmn2[x].fr)
                if (mn.sc!=tmn2[x].sc)
                    mn2=tmn2[x];
        }
        return {mn,mn2};
    }
}
using namespace BIT;
void solve(int u){
    // cout<<u<<'\n';
    vis[u]=1;
    st.clear();
    st.push_back({a[u],0,0});
    for (auto v:e[u]){
        if (vis[v])
            continue;
        col[v]=v;
        mna[v]=min(a[u],a[v]);
        sb[v]=b[v];
        init(v,u);
    }
    sort(st.begin(),st.end());
    m=0;
    int _=b[u];
    for (auto i:st)
        tb[++m]=i.b+_;
    sort(tb+1,tb+m+1);
    m=unique(tb+1,tb+m+1)-tb-1;
    // fo(i,1,m)
    //     cout<<tb[i]<<' ';
    // cout<<'\n';
    for (auto i:st){
        int a=i.a,b=i.b,c=i.c;
        // cout<<a<<' '<<b<<' '<<c<<'\n';
        int lim=(V+a-1)/a-b;
        // cout<<"sblim: "<<lim<<' ';
        lim=lower_bound(tb+1,tb+m+1,lim)-tb;
        // cout<<lim<<'\n';
        pair<pii,pii>rt=query(lim);
        // cout<<rt.fr.fr<<' '<<rt.sc.fr<<'\n';
        if (c==rt.fr.sc)
            rs=min(rs,b+rt.sc.fr);
        else rs=min(rs,b+rt.fr.fr);
        // cout<<"Rs: "<<rs<<'\n';
        int rb=upper_bound(tb+1,tb+m+1,b+_)-tb-1;
        add(rb,{b+_,c});
        // cout<<"sbrb: "<<b+_<<' '<<rb<<'\n';
    }
    // cout<<'\n';
    for (auto i:pos)
        tmn[i]=tmn2[i]={1e18,0};
    pos.clear();
    for (auto v:e[u]){
        if (vis[v])
            continue;
        rt=0,mn=1e18;
        findrt(v,u,siz[v]);
        solve(rt);
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>V;
    fo(i,1,n){
        cin>>a[i]>>b[i];
        if (a[i]*b[i]>=V)
            rs=min(rs,b[i]);
        tmn[i]=tmn2[i]={1e18,0};
    }
    fo(i,1,n-1){
        int u,v;
        cin>>u>>v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    mn=1e18;
    solve(1);
    cout<<rs<<'\n';
    return 0;
}
```
