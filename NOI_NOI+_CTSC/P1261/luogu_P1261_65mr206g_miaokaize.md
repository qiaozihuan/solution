~~老师说，遇到省选题，先不要无脑思考，先暴力。~~  
~~不会正解就写暴力，不空题就是胜利。。~~  

其实这题暴力再优化就行。

## 题目大意

每个服务器都有自己的**等级** $rank$。  
服务器会且只会对**离自己更近且等级更高的服务器**感兴趣。  
求最多**感兴趣的对数**。

## 思路

因为 $rank \le 10$，那我们就可以对 $rank$ 下手**剪枝**。  
定义 $far_{i,x}$ 表示节点 $i$ 到所有 $rank \ge x$ 的节点的最近距离。  
要求 $rank \ge x$ 的节点的最近距离，其实可以先求节点 $i$ 到任意一个 $rank = x$ 的节点的最短距离，再扩展到 $rank \ge x$ 的最近距离。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxr = 10 + 5;
const int maxn = 30000 + 10;
const int INF = 1e9;
vector<int> redge[maxr];
int n,m;
int far[maxn][maxr];
int r[maxn];
int ans;
vector<pair<int,int>> g[maxn];
void rdijkstra(int x){           //far : 节点 i 到任意一个 rank = x 的节点的最短距离。
    for(int i=1;i<=n;i++)
        far[i][x]=INF;
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;
    for(int p : redge[x]){
        far[p][x] = 0;
        pq.push({0,p});
    }
    while(!pq.empty()){
        int d = pq.top().first;
        int now = pq.top().second;
        pq.pop();
        if(d!=far[now][x]) continue;
        for(auto idx : g[now]){
            int to = idx.first;
            int w = idx.second;
            if(far[to][x] > d + w){
                far[to][x] = d + w;
                pq.push({far[to][x],to});
            }
        }
    }
}
void wk(){              //far : 节点 i 到所有 rank >= x 的节点的最近距离
    for(int i = 1; i <= n; i++){
        for(int x = 9; x >= 1; x--){           //倒推
            far[i][x] = min(far[i][x], far[i][x + 1]);
        }
    }
}
void dijkstra(int s){
    vector<int> dis(n + 1, INF);
    vector<bool> ok(n + 1, false);
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;
    dis[s] = 0;
    pq.push({0, s});
    while(!pq.empty()){
        int d = pq.top().first;
        int now = pq.top().second;
        pq.pop();
        if (d != dis[now])continue;
        if (!ok[now]) {
            ans++;
            ok[now] = true;
        }
        for (auto idx : g[now]){
            int to = idx.first;
            int w = idx.second;
            if (dis[to] > d + w){
                dis[to] = d + w;
                if (dis[to] < far[to][r[s] + 1]){
                    pq.push({dis[to], to});
                }
            }
        }
    }
}
int main(){
    cin >> n >> m;
    for (int i=1;i<=n;++i){
        cin >> r[i];
        redge[r[i]].push_back(i);
    }
    for (int i=1;i<=m;++i){
        int u, v, t;
        cin >> u >> v >> t;
        g[u].push_back({v,t});
        g[v].push_back({u,t});
    }
    for (int i=1;i<=10;++i) rdijkstra(i);    
    wk();
    for (int i=1;i<=n;++i) dijkstra(i);
    cout<<ans;
    return 0;
}
```

如果 $dis_{to} \ge far_{to,\, rank_s + 1}$，说明已经有一个等级比$s$更高的节点 $u$ 满足 $\delta(to, u) \le \delta(s, to)$。那么对于任何从 $to$ 出发能到达的节点 $v$，都有 $
\delta(s, v) = \delta(s, to) + \delta(to, v) \ge \delta(to, u) + \delta(to, v) \ge \delta(u, v)
$，所以 $s$ 不会对 $v$ 感兴趣。因此剪枝不会漏掉答案。
