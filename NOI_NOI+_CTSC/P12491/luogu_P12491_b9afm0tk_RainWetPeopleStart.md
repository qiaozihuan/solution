感觉比较简单。

使用点分治，统计跨过分治中心的路径的贡献。

设当前分治中心为 $u$，对点 $v$ 求出 $(x,y)$ 表示 $v$ 到 $u$ 路径上 $a$ 的最小值和 $b$ 的边权和。

使用哈夫曼树合并的方式处理子树间的贡献，这样统计贡献可以抽象为下面的问题：

给定二元组序列 $(x_i,y_i)$，需要找到 $i,j$ 满足 $\min(x_i,x_j)(y_i+y_j)\ge V$ 且 $y_i+y_j$ 最小。

按 $x$ 从大到小加入，新加入 $i$ 时只计算 $\min(x_i,x_j)=x_i$ 的部分，可以转化为对 $y$ 的一维偏序，用 set 维护即可。

复杂度看起来是 $O(n\log^3n)$，但是代价可以写成 $T(n)=\sum\limits_{i} (s_i\log n\log \frac{n}{s_i}+T(s_i))$（这里 $s_i$ 的和为 $n$），可以转化为 $T(n)=\sum\limits_{i} (s_i\log^2 n-s_i\log n\log s_i+T(s_i))$，$-s_i\log n\log s_i$ 部分会被 $T(s_i)$ 带来的 $s_i\log^2 s_i$ 抵消掉，因此可以分析到 $O(n\log^2n)$。

代码：

```cpp
#include<bits/stdc++.h>
#define mk make_pair
#define fi first
#define se second
using namespace std;
using pii=pair<int,int>;
using ll=long long;
using i128=__int128_t;
const int N=2e5+10;
bool vis[N];
vector<int> E[N];
int siz[N],n;ll a[N],b[N],V;
ll mn[N],sum[N],ans=1e18;
int bel[N];
vector<int> nodes[N];
void dfs(int u,int pa,int rt){
    siz[u]=1;bel[u]=rt;nodes[rt].push_back(u);
    mn[u]=min(mn[pa],a[u]);sum[u]=sum[pa]+b[u];
    for(auto v:E[u]){
        if(v==pa||vis[v]) continue;
        dfs(v,u,rt);siz[u]+=siz[v];
    }
}
pii getz(int u,int pa,int szall){
    pii res=mk(1e9,0);int mx=szall-siz[u];
    for(auto v:E[u]){
        if(v==pa||vis[v]) continue;
        res=min(res,getz(v,u,szall));
        mx=max(mx,siz[v]);
    }return min(res,mk(mx,u));
}
bool cmp(int x,int y){return mn[x]>mn[y];}
void divide(int u){
    if(a[u]*b[u]>=V) ans=min(ans,b[u]);
    priority_queue<pii,vector<pii>,greater<pii>> pq;
    nodes[u].clear();nodes[u].push_back(u);pq.emplace(1,u);
    vis[u]=1;mn[u]=a[u],sum[u]=0,bel[u]=u;
    for(auto v:E[u]){
        if(vis[v]) continue;
        nodes[v].clear();dfs(v,u,v);
        pq.emplace(nodes[v].size(),v);
    }
    while(pq.size()>1){
        pii ux=pq.top();pq.pop();
        pii uy=pq.top();pq.pop();
        int x=ux.se,y=uy.se;
        for(auto ed:nodes[x]) nodes[y].push_back(ed);
        sort(nodes[y].begin(),nodes[y].end(),cmp);nodes[x].clear();
        set<ll> stx,sty;stx.insert(1e18);sty.insert(1e18);
        for(auto ed:nodes[y]){
            ll lim=(V+mn[ed]-1)/mn[ed];lim-=(sum[ed]+b[u]);
            //cout<<mn[ed]<<' '<<lim<<endl;
            if(bel[ed]==x){
                stx.insert(sum[ed]);
                ans=min(ans,sum[ed]+b[u]+*sty.lower_bound(lim));
            }else{
                sty.insert(sum[ed]);
                ans=min(ans,sum[ed]+b[u]+*stx.lower_bound(lim));
            }bel[ed]=y;
        }pq.emplace(nodes[y].size(),y);
        //cout<<u<<' '<<x<<' '<<y<<' '<<ans<<endl;
    }
    for(auto v:E[u]){
        if(vis[v]) continue;
        divide(getz(v,u,siz[v]).se);
    }
    
}
int main(){
    //freopen("c.in","r",stdin);
    //freopen("c.out","w",stdout);
    cin>>n>>V;mn[0]=1e18;
    for(int i=1;i<=n;i++) cin>>a[i]>>b[i];
    for(int i=1;i<n;i++){
        int u,v;cin>>u>>v;
        E[u].push_back(v);
        E[v].push_back(u);
    }
    dfs(1,0,1);divide(getz(1,0,n).se);
    cout<<ans<<endl;
    return 0;
}
```
