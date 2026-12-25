~~这题没说数据随机，ODT & BIT 怎么过了。~~

操作一看起来就是区间赋值，上个 ODT 先。

操作二好像有点难搞，因为要把 ODT 上所有值 $= c_i$ 的位置全部 $+d$。

那么不妨对于每个城市 $i$ 开一个 $add_i$ 表示这个城市总共被加了多少。

但是如果只是进行简单加和，我们在最后计算答案的时候就可能会把**在这个人到达这个城市之前，这个城市累加过的评分**给算上。

那么就可以在操作一 `assign` 的时候维护一个树状数组，每次修改的时候先把第 $i$ 个人**此时所在的城市**的评分 $add_u$ 加上，再把**此时要去的城市**的评分 $add_v$ 减掉。过一段时间后，在查询第 $i$ 个人的评分时加上**当前所在城市**的评分 $add_v'$，就可以得到 $i$ 在这段时间里由城市 $v$ 累加产生的评分了。

感觉代码挺清楚的。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=2e5+10;
int n,m,q,a[N],add[N];
int dep[N],fa[19][N];
vector<int>g[N];

void dfs(int x,int f) {
    dep[x]=dep[fa[0][x]=f]+1;
    for(int i=1;i<19;++i) fa[i][x]=fa[i-1][fa[i-1][x]];
    for(int to: g[x]) if(to!=f) dfs(to,x);
}

int lca(int u,int v) {
    if(dep[u]<dep[v]) swap(u,v);
    for(int i=18;~i;--i)
        if(dep[u]-(1<<i)>=dep[v])
            u=fa[i][u];
    if(u==v) return u;
    for(int i=18;~i;--i)
        if(fa[i][u]!=fa[i][v])
            u=fa[i][u],v=fa[i][v];
    return fa[0][u];
}

int getd(int u,int v) {
    return dep[u]+dep[v]-(dep[lca(u,v)]<<1);
}

struct BIT {
    int t[N];
    #define lb(x) (x&-x)
    void upd(int x,int v) { for(;x<=m;x+=lb(x)) t[x]+=v; }
    int qry(int x,int v=0) { for(;x;x-=lb(x)) v+=t[x]; return v; }
} tr;

struct Node {
    int l,r; mutable int v;
    friend bool operator <(const Node &x,const Node &y) {
        return x.l<y.l;
    }
};

set<Node>S;
auto split(int x) {
    auto it=S.lower_bound({x,0,0});
    if(it!=S.end()&&it->l==x) return it; --it;
    int l=it->l,r=it->r,v=it->v;
    S.erase(it),S.insert({l,x-1,v});
    return S.insert({x,r,v}).first;
}

void assign(int l,int r,int v) {
    auto itr=split(r+1),itl=split(l);
    for(auto it=itl;it!=itr;++it) {
        int dis=getd(v,it->v);
        tr.upd(it->l,-dis+add[it->v]-add[v]);
        tr.upd(it->r+1,dis-add[it->v]+add[v]);
    }
    S.erase(itl,itr),S.insert({l,r,v});
}

int city(int x) { return (--S.upper_bound({x,0,0}))->v; }
void solve() {
    char op; cin>>op;
    if(op=='t') {
        int l,r,v; cin>>l>>r>>v;
        assign(l,r,v);
    } else if(op=='e') {
        int x,v; cin>>x>>v;
        add[x]+=v;
    } else {
        int x; cin>>x;
        cout<<tr.qry(x)+add[city(x)]<<'\n';
    }
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>m>>q;
    for(int i=1;i<=m;++i) cin>>a[i],S.insert({i,i,a[i]});
    for(int i=1,u,v;i<n;++i)
        cin>>u>>v,g[u].push_back(v),g[v].push_back(u);
    dfs(1,0);
    while(q--) solve();
    return 0;
}
```
