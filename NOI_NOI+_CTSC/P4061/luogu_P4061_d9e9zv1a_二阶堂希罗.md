介绍一种大力💪 bitset 达到 $O(\frac{n^2+nm}{w})$ 的做法。 

首先我们对起点和终点跑一遍 dijkstra。先考虑枚举点对 $(x,y)$ 之后如何判定这对点对是否满足要求。

对于第一个条件，我们在 dijkstra 中可以顺带求出到某个点的最短路径数量，那么如果两个点的最短路径数量加起来就是最短路径数量总数，则其满足要求。

对于第二个条件，我们大力💪使用 bitset，$bt_x$ 记录经过点 $x$ 的最短路包含的点，那么直接判断 $x,y$ 的 $bt_x,bt_y$ 是否包含另外一个数即可。

这样由于枚举点对是 $O(n^2)$ 的。继续考虑优化。

我们考虑在枚举点对时直接省略第一个判断，定义 $S_i$ 表示满足经过它的最短路径有 $i$ 条的点的集合，那么对于一个点 $x$，只需要枚举一个 $S$。

然后我们发现这个枚举完全没有必要，对于 $x$，其贡献的答案就是 $|S|-|S\cap bt_x|$。其中 $bt_x$ 是前文所述的经过点 $x$ 的最短路包含的点的集合。大力💪使用 bitset 即可优化到 $O(\frac{n^2+nm}{w})$。

下面是代码：

::::info[代码]
```cpp
#include<iostream>
#include<cstdio>
#include<bitset>
#include<vector>
#include<queue>
#include<unordered_map>
#define int long long
#define PII pair<int,int>
using namespace std;
const int mod=998244353;
int n,m,S,T,dis[2][50005],vis[50005],cnt[50005],tot,ans,val[2][50005],cur;
vector<PII>s[50005];
vector<int>q;
bitset<50005>bt[2][50005],vv[50005];
unordered_map<int,int>mp;
inline void dij(int rt){
    for(int i=1;i<=n;i++) dis[rt][i]=1e18,vis[i]=0;
    priority_queue<PII,vector<PII>,greater<PII> >q;
    if(rt==0) dis[rt][S]=0,q.push({0,S}),val[rt][S]=1;
    else dis[rt][T]=0,q.push({0,T}),val[rt][T]=1;
    while(q.size()){
        int x=q.top().second;q.pop();
        if(vis[x]) continue;
        vis[x]=1;bt[rt][x][x]=1;
        for(int i=0;i<s[x].size();i++){
            int y=s[x][i].first,w=s[x][i].second;
            if(dis[rt][y]>dis[rt][x]+w){
                dis[rt][y]=dis[rt][x]+w;
                bt[rt][y]=bt[rt][x];val[rt][y]=val[rt][x];
                q.push({dis[rt][y],y});
            }else if(dis[rt][y]==dis[rt][x]+w) bt[rt][y]|=bt[rt][x],val[rt][y]+=val[rt][x],val[rt][y]%=mod;
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>n>>m>>S>>T;
    for(int i=1;i<=m;i++){
        int x,y,w;cin>>x>>y>>w;
        s[x].push_back({y,w});
        s[y].push_back({x,w});
    }
    dij(0);dij(1);
    if(dis[0][T]==1e18){
        cout<<n*(n-1)/2<<'\n';
        return 0;
    }
    for(int i=1;i<=n;i++) vis[i]=0;
    for(int i=1;i<=n;i++) if(dis[0][i]+dis[1][i]==dis[0][T]) tot++,vis[i]=1;
    for(int i=1;i<=n;i++) if(vis[i]) q.push_back(i);
    for(int i=1;i<=n;i++){
        if(!vis[i]) continue;
        if(!mp.count(val[0][i]*val[1][i]%mod)) mp[val[0][i]*val[1][i]%mod]=++cur;
        vv[mp[val[0][i]*val[1][i]%mod]][i]=1;
    }
    // cout<<'\n';
    for(int x=0;x<q.size();x++){
        int i=q[x];
        if(val[0][i]*val[1][i]%mod==val[0][T]) ans+=2*(n-tot);
        else{
            int res=(val[0][T]-val[0][i]*val[1][i]%mod+mod)%mod;
            if(!mp.count(res)) continue;
            int id=mp[res];
            ans+=vv[id].count()-(vv[id]&(bt[0][i]|bt[1][i])).count();
        }
    }
    cout<<ans/2<<'\n';
    return 0;
}
```
::::
