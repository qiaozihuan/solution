令 $S_{u,i}$ 表示 $u$ 的 $i - son$ 集合，再令 $dp_{u,i},sum_{u,i},sz_{u,i}$ 分别表示 $\sum_{j,k \in S_{u,i}} dis(j,k),\sum_{j \in S_{u,i}} dis(u,i),|S_{u,i}|$。

然后因为 $i$ 小于等于 $u$ 子树内最长链长度，所以可以长链剖分优化，具体而言，每次把轻儿子 $dp_{v,i}$ 合并到 $dp_{u,i+1}$ 上时可以直接暴力，但是继承重儿子的 dp 数组时需要维护一个形如将每个 $sum_{u,i}$ 加上 $sz_{u,i} \times w$ 的操作，于是对于每个点维护一个懒标记 $tag_u$ 表示真实的 $sum_{u,i}$ 为 $sum_{u,i} + tag_u \times sz_{u,i}$ 即可，注意继承重儿子的 $tag$ 以及轻儿子的 $sz_{v,i}$ 对 $tag_u$ 的贡献要删掉。

在链顶分配空间可以做到小常数 $O(n)$ 空间。

转移式见代码，代码中数组下标是反着排的。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e6+114;
const int mod = 1e9+7;
vector< pair<int,int> > E[maxn];
int n,q,maxdep[maxn];
int son[maxn],cost[maxn];
int id[maxn];
int tot;
int dp[maxn],sum[maxn],sz[maxn];
void dfs(int u,int fa){
    for(pair<int,int> nxt:E[u]){
        int v=nxt.first,w=nxt.second;
        if(v!=fa){
            dfs(v,u);
            maxdep[u]=max(maxdep[u],maxdep[v]+1);
            if(maxdep[v]>=maxdep[son[u]]) son[u]=v,cost[u]=w;
        }
    }
}
int val(int u,int i){return (1ll*sum[i+id[u]]+1ll*cost[u]*sz[i+id[u]])%mod;}
int answer[maxn];
vector< pair<int,int> >ask[maxn];
void DP(int u,int fa){
    if(son[u]!=0){
        id[son[u]]=id[u];
        DP(son[u],u);
        id[u]=id[son[u]];
        cost[u]=(cost[son[u]]+cost[u])%mod;
    }
    dp[id[u]+maxdep[u]]=0;
    sum[id[u]+maxdep[u]]=(mod-cost[u])%mod;
    sz[id[u]+maxdep[u]]=1;
    for(pair<int,int> nxt:E[u]){
        int v=nxt.first,w=nxt.second;
        if(v!=fa&&v!=son[u]){
            id[v]=tot;
            tot+=(maxdep[v]+1);
            DP(v,u);
            int c=maxdep[u]-maxdep[v]-1;
            for(int i=0;i<=maxdep[v];i++){
                dp[id[u]+i+c]=(1ll*dp[id[u]+i+c]+dp[id[v]+i]+1ll*sz[id[u]+i+c]*((1ll*val(v,i)+1ll*sz[id[v]+i]*w%mod)%mod)%mod+1ll*sz[id[v]+i]*val(u,i+c)%mod)%mod;
                sz[id[u]+i+c]=sz[id[u]+i+c]+sz[id[v]+i];
                sum[id[u]+i+c]=(1ll*sum[id[u]+i+c]+mod-(1ll*cost[u]*sz[id[v]+i]%mod))%mod;
                sum[id[u]+i+c]=(1ll*sum[id[u]+i+c]+val(v,i)+1ll*sz[id[v]+i]*w%mod)%mod;
            }
        }
    }
    E[u].clear();
    for(pair<int,int> query:ask[u]){
        if(query.first<=maxdep[u]) answer[query.second]=dp[id[u]+maxdep[u]-query.first];
    }
    ask[u].clear();
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<n;i++){
        int u,v,w;
        cin>>u>>v>>w;
        E[u].push_back(make_pair(v,w));
        E[v].push_back(make_pair(u,w));
    }
    for(int i=1;i<=q;i++){
        int u,k;
        cin>>u>>k;
        if(1<=u&&u<=n) ask[u].push_back(make_pair(k,i));
    }
    dfs(1,0);
    tot+=(maxdep[1]+1);
    DP(1,0);   
    for(int i=1;i<=q;i++) cout<<answer[i]<<'\n';
    return 0;
}
```
