模拟费用流基础练习题。

考虑如下费用流连边：每只鼹鼠连边 $(S,p_i,1,0)$，每条树边连边 $(u,v,\infty,1),(v,u,\infty,1)$，每个点连边 $(u,T,c_u,0)$。

问题被我们转化为每次给第 $i$ 只鼹鼠流量后的最小费用最大流。

观察一下这个图中只有树边的反边是有意义的，因为连向源点或者汇点的边取反后如果要走就有负环了，并且树边的反边意义是撤销经过其的流量。

观察到每次增广必是从 $p_i$ 出发走到一个 $j$，因为最短路没有负环的情况下不会走重复点，所以这次增广的代价就是 $p_i$ 到 $j$ 的最小费用简单路径。

于是考虑 $dp_i$ 表示从点 $i$ 出发到其子树中的点的最小费用路径，并记下最优决策，每次加入点时枚举 $lca(p_i,j)$，并计算相对应的最小费用路径，取出最小的增广并暴力给增广路上的边的反边加流量即可。然后在从 $p_i,j$ 出发向上 pushup 更新 $dp_i$。

时间复杂度 $O(n \log n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn = 1e5+114;
const int inf = 1e18;
int dep[maxn],n,m;
pair<int,int> dp[maxn];//u 到子树内存在点的最小权 子树内最小点
int fa[maxn],son[maxn][2];//到父亲 到左右儿子的反边（费用为 -1）数量
int c[maxn];
void pushup(int u){ 
    if(u==0) return ;
    dp[u]=make_pair(inf,-1);
    if(c[u]>0) dp[u]=min(dp[u],make_pair(0*1ll,u));
    if((u<<1)<=n){
        if(son[u][0]>0) dp[u]=min(dp[u],make_pair(dp[u<<1].first-1,dp[u<<1].second));
        else dp[u]=min(dp[u],make_pair(dp[u<<1].first+1,dp[u<<1].second));     
    }
    if((u<<1|1)<=n){
        if(son[u][1]>0) dp[u]=min(dp[u],make_pair(dp[u<<1|1].first-1,dp[u<<1|1].second));
        else dp[u]=min(dp[u],make_pair(dp[u<<1|1].first+1,dp[u<<1|1].second));       
    }
    pushup(u>>1);
}
void solve(int u,int v){
    //u to v 增广
    while(u!=v){
        if(dep[u]>dep[v]) (fa[u]>0?fa[u]--:son[u>>1][u&1]++),u>>=1;
        else (son[v>>1][v&1]>0?son[v>>1][v&1]--:fa[v]++),v>>=1;
    }
    return ;
}
void dfs(int u){
    if(u>n) return ;
    dep[u]=dep[u>>1]+1;
    dfs(u<<1),dfs(u<<1|1);
    pushup(u);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>c[i];
    dfs(1);
    int ans=0;
    for(int i=1;i<=m;i++){
        int u;
        cin>>u;
        pair<int,int> ch=dp[u];
        int x=u;
        int s=0;
        while(x>1) s+=(fa[x]>0?1:-1),x>>=1,ch=min(ch,make_pair(dp[x].first-s,dp[x].second));
        ans+=ch.first;
        int v=ch.second;
        solve(u,v);
        c[v]--;
        pushup(u),pushup(v);
        cout<<ans<<' ';
    }
    return 0;
}
```
