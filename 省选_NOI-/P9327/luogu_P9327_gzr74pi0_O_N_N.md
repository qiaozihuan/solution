这里提供一种又臭又长的幽默但是好理解（？）的构造逼近的做法。

显然点与点之间有边，也有许多边组成的最短边，一旦许多边组成的最短边的长度小于这两个点直接链接的一条边，那么这两个点直接连接的一条边显然是构不成最短边的。

基于这么一个纯粹无比的思想，我们用 Dijkstra 求出每个点之间的最短路径的表，然后试着观察所有的边，一旦这个边大于这两个点的最短路径，那么它就是不能组成合法答案的边。

这样就完成了第一步筛选。

显然的，如果我们单纯地在每次求最短路径时特判路径相等的情况，我们一般就取价值最低的情况，但是这是不对的，就是多个一个点到多个点的最短距离的价值最低的总和不等于多个点到多个点的最短距离的价值最低的总和。

如何取多个点到多个点的最短距离的价值最低的总和呢？我们就必须总体考虑。我们继续筛选（这怎么筛选？），很简单，我们把经过第一次筛选后的边搞进来，然后对价值进行降序排序，我们先对价值高的边，哎，给它丢了，看看点与点之间的最短路径发生变化了没有，如果没有，哎？那就先把这个边丢了；如果点与点之间的最短路径变化了，那肯定是由原来的最短路径变得更次的最短路径了。那这条边肯定删不得。

为什么要对它进行一个价值为基准的降序排序呢？因为点与点之间可能存在相同的最短距离，但是价值不同，如果我们先删了价值小的，那么价值大的就删不了了，所以我们要先删价值大的，再删价值小的。

下面是代码：
```cpp
#include <bits/stdc++.h>
using namespace  std;
typedef long long ll;
void p9327(){
    struct Edge {
        int u, v;
        ll l, c;
        bool active; // 标记当前候选边是否还保留
    };
    int n, m;
    cin >> n >> m;
    // 输入 m 条边，每条边的格式为 u, v, l, c
    vector<tuple<int,int,ll,ll>> inputEdges;
    for (int i = 0; i < m; i++){
        int u, v;
        ll l, c;
        cin >> u >> v >> l >> c;
        inputEdges.emplace_back(u, v, l, c);
    }

    // 构造原图（无向）用于计算所有点间的最短距离
    vector<vector<pair<int,ll>>> graph(n+1);
    for(auto &e : inputEdges){
        int u, v;
        ll l, c;
        tie(u, v, l, c) = e;
        graph[u].emplace_back(v, l);
        graph[v].emplace_back(u, l);
    }

    // 对每个点 s 运行 Dijkstra，计算 dist[s][*]
    vector<vector<ll>> dist(n+1, vector<ll>(n+1, LLONG_MAX));
    for (int s = 1; s <= n; s++){
        priority_queue<pair<ll,int>, vector<pair<ll,int>>, greater<>> pq;
        dist[s][s] = 0;
        pq.emplace(0, s);
        while(!pq.empty()){
            auto [d, u] = pq.top();
            pq.pop();
            if(d != dist[s][u]) continue;
            for(auto &edge: graph[u]){
                int v = edge.first;
                ll w = edge.second;
                if(dist[s][v] > d + w){
                    dist[s][v] = d + w;
                    pq.emplace(dist[s][v], v);
                }
            }
        }
    }
    // 筛选候选边：只有当一条边的长度等于它对应两点的最短距离时，才可能出现在最短路中
    // 对于同一对端点，只保留维护费用最小的一条
    map<pair<int,int>, ll> best; // key: (min(u,v), max(u,v)) -> 最小维护费用
    for(auto &e : inputEdges){
        int u, v;
        ll l, c;
        tie(u, v, l, c) = e;
        if(dist[u][v] == l){ // 是候选边
            int a = min(u,v), b = max(u,v);
            pair<int,int> key = {a, b};
            if(best.find(key) == best.end() || best[key] > c){
                best[key] = c;
            }
        }
    }
    // 将候选边存入 cand 数组中
    vector<Edge> cand;
    for(auto &pr : best){
        int u = pr.first.first, v = pr.first.second;
        ll c = pr.second;
        ll l = dist[u][v]; 
        cand.push_back({u, v, l, c, true});
    }

    // 为方便 Dijkstra，构造每个顶点到候选边的“邻接表”
    int K = cand.size();
    vector<vector<int>> inc(n+1);  // inc[u] 存储所有候选边的下标，其一端为 u
    for (int i = 0; i < K; i++){
        int u = cand[i].u, v = cand[i].v;
        inc[u].push_back(i);
        inc[v].push_back(i);
    }
    // 反向删除：按维护费用降序处理候选边
    vector<int> order(K);
    iota(order.begin(), order.end(), 0);
    sort(order.begin(), order.end(), [&](int i, int j){
        return cand[i].c > cand[j].c;
    });

    // 对每条边尝试删除：删除后从 u 跑 Dijkstra 检查到 v 的距离是否仍为 l
    for (int idx : order){
        if(!cand[idx].active) continue; // 已删除则跳过
        int u = cand[idx].u, v = cand[idx].v;
        ll len = cand[idx].l;

        // 暂时删除这条边
        cand[idx].active = false;

        // 在当前候选图中，用 Dijkstra 从 u 求到 v 的最短距离
        vector<ll> d(n+1, LLONG_MAX);
        priority_queue<pair<ll,int>, vector<pair<ll,int>>, greater<>> pq;
        d[u] = 0;
        pq.emplace(0, u);
        while(!pq.empty()){
            auto [curd, cur] = pq.top();
            pq.pop();
            if(curd != d[cur]) continue;
            if(curd > len) continue; // 当前距离已经超过 len，无须继续
            for (int edgeIdx : inc[cur]){
                if(!cand[edgeIdx].active) continue;
                int nxt = (cand[edgeIdx].u == cur ? cand[edgeIdx].v : cand[edgeIdx].u);
                ll w = cand[edgeIdx].l;
                if(d[nxt] > curd + w){
                    d[nxt] = curd + w;
                    pq.emplace(d[nxt], nxt);
                }
            }
        }

        // 如果 u 到 v 的最短距离不再等于 len，则不能删除此边，恢复它
        if(d[v] != len){
            cand[idx].active = true;
        }
    }

    // 答案为保留的候选边费用之和
    ll ans = 0;
    for(auto &e : cand){
        if(e.active) ans += e.c;
    }
    cout << ans << "\n";
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    p9327();
    return 0;
}
```
