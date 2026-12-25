首先，一个经理只有雇佣和不雇佣两种状态，那么我们把雇佣定为源点，不雇佣定为汇点，那么我们就可以得到：

1. 从源点到 $i$ 连流量为 $\sum_{j=1}^n e_{i,j}$ 的边，因为雇佣了他就会产生这些收益。
2. 从 $i$ 到汇点连流量为 $a_i$ 的边，因为不雇佣他就会避免这些支出。

我们还可以得出，总收益 $sum$ 就是 $\sum_{i=1}^n\sum_{j=1}^n e_{i,j}$，答案就是 $sum-ans$。

这里解释一下：全部雇佣的收益就是 $\sum_{i=1}^n\sum_{j=1}^n e_{i,j}$，每雇佣一个人 $i$ 流量就加 $a_i$（网络流的性质），多花了 $a_i$，所以答案减少 $a_i$，不雇佣一个人流量就加 $\sum_{j=1}^n e_{i,j}$，少赚了 $\sum_{j=1}^n e_{i,j}$，所以答案减少 $\sum_{j=1}^n e_{i,j}$，证毕。

如果两个人都选，能多赚 $e_{i,j}$，如果有一个不选，会倒扣 $e_{i,j}$，利润差为 $e_{i,j}\times 2$。所以我们从 $i$ 向 $j$ 连一条流量为 $e_{i,j}\times 2$ 的边，这样一旦两个人中有一个人没选，这条边就会断掉，相当于少赚了 $e_{i,j}\times 2$。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1003,inf=1e9;
int n,m,s,t,a[N],b[N],e[N][N],del[N],dis[N],sum,ans;
struct node{
    int v,w,l;
};
vector<node>G[N];
bool bfs(){
    for(int i=1;i<=t;i++) dis[i]=inf;
    memset(del,0,sizeof del);
    queue<int>q;
    q.push(s);
    dis[s]=0;
    while(q.size()){
        int u=q.front();
        q.pop();
        for(int i=0;i<G[u].size();i++){
            int v=G[u][i].v;
            if(G[u][i].w>0&&dis[v]==inf){
                q.push(v);
                dis[v]=dis[u]+1;
                if(v==t) return 1;
            }
        }
    }
    return 0;
}
int dfs(int u,int sum){
    if(u==t) return sum;
    int k,ans=0;
    for(int i=del[u];i<G[u].size()&&sum;i++){
		del[u]=i;
		int v=G[u][i].v;
		if(G[u][i].w>0&&dis[u]+1==dis[v]){
			k=dfs(v,min(sum,G[u][i].w));
            if(!k) dis[v]=inf;
			G[u][i].w-=k;
			G[v][G[u][i].l].w+=k;
			sum-=k;
			ans+=k;
		}
    }
    return ans;
}
signed main(){
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            cin>>e[i][j];
            b[i]+=e[i][j];
            sum+=e[i][j];
        }
    }
    s=n+1,t=n+2;
    for(int i=1;i<=n;i++){
        G[s].push_back({i,b[i],G[i].size()});
        G[i].push_back({s,0,G[s].size()-1});
        G[i].push_back({t,a[i],G[t].size()});
        G[t].push_back({i,0,G[i].size()-1});
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            G[i].push_back({j,e[i][j]*2,G[j].size()});
            G[j].push_back({i,0,G[i].size()-1});
        }
    }
    while(bfs()) ans+=dfs(s,inf);
    cout<<sum-ans;
}
```
