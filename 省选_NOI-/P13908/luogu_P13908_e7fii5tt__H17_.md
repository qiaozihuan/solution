## 题目分析

考虑什么顺序最优，感性理解为加边发现一开始肯定使用垃圾的边浪费在没什么点的地方。但是这很不直观，题解的证明很神仙：加的权值相当于断开点对乘边权，而一开始先删长的边可以尽量利用最长边来搞最多的点对（也就是每个点对都取的一定是最大的边）。

其实直接可以用平衡树乱分裂 DFS 序上的区间维护联通块（也就是分裂子树），但是太难写了。

由于有加边，然后考虑建一个 Kruskal 重构树，这是我第一次写，代码有点丑。我们发现每个联通块都是重构树的区间。然后我们发现需要区间修改、单点修改（这引发我们需要单点查询）、以及全局查询。

全局查询是容易的，你可以直接用变量这种数据结构维护。剩下单点查询和区间修改是 BIT 的板子。

于是时间复杂度 $O(n\log n)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define ALL(x) x.begin(),x.end()
#define lowbit(x) ((x)&(-(x)))
using namespace std;
constexpr int N=1e5+1,Inf=0x3f3f3f3f3f3f3f3fll;
int n,fa[N<<1],tot,dtot,dfn[N<<1],pos[N<<1],ls[N<<1],rs[N<<1],x,ans,f[N<<1];
vector<tuple<int,int,int,int> >ed;
vector<pair<int,int> >e[N<<1];
pair<int,int>seg[N<<1];
void init(){
    for(int i=0;i<(N<<1);i++)
        fa[i]=i;
    return;
}
int findfa(int u){
    return fa[u]==u?u:(fa[u]=findfa(fa[u]));
}
void merge(int u,int v,int w){
    u=findfa(u),v=findfa(v);
    fa[v]=u;
    e[u].push_back({v,w}),e[v].push_back({u,w});
    return;
}
void dfs(int u,int fa){
    if(ls[fa]==0)
        ls[fa]=u;
    else
        rs[fa]=u;
    if(u<=n){
        dfn[u]=(++dtot);
        seg[u]={dtot,dtot};
        return;
    }
    int minv=Inf,maxv=-Inf;
    for(auto[v,w]:e[u]){
        if(v==fa)
            continue;
        dfs(v,u);
        minv=min(minv,seg[v].first),maxv=max(maxv,seg[v].second);
    }
    seg[u]={minv,maxv};
    return;
}
void add_base(int x,int k){
    for(;x<=n;x+=lowbit(x))
        f[x]+=k;
    return;
}
int qry_base(int x){
    int ret=0;
    for(;x;x-=lowbit(x))
        ret+=f[x];
    return ret;
}
void add(int l,int r,int val){
    x+=(r-l+1)*val;
    return add_base(l,val),add_base(r+1,-val);
}
int qry(int val){
    return qry_base(val);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(nullptr),cout.tie(nullptr);
    init();
    cin>>n;
    for(int i=1,u,v,w;i<n;i++){
        cin>>u>>v>>w;
        ed.push_back(make_tuple(u,v,w,i));
    }
    sort(ALL(ed),[](tuple<int,int,int,int>a,tuple<int,int,int,int>b)->bool{
        auto[u1,v1,w1,id1]=a;
        auto[u2,v2,w2,id2]=b;
        return(w1!=w2)?(w1>w2):(id1<id2);
    });
    reverse(ALL(ed));
    tot=n;
    for(auto[u,v,w,id]:ed){
        pos[id]=(++tot);
        merge(tot,u,w),merge(tot,v,w);
    }
    dfs(tot,0);
    reverse(ALL(ed));
    for(auto[u,v,w,id]:ed){
        int pt=pos[id],point,val;
        auto[l1,r1]=seg[ls[pt]];
        auto[l2,r2]=seg[rs[pt]];
        cin>>point>>val;
        point^=x,val^=x;
        add(l1,r1,w*(r2-l2+1)),add(l2,r2,w*(r1-l1+1));
        add(dfn[point],dfn[point],val-qry(dfn[point]));
        ans^=x;
    }
    cout<<ans;
    return 0;
}
```
