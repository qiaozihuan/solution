显然，删除非最短路上的路线是没用的，我们只需要关心所有最短路径所构成的图 $G^{\prime}$。

为了让最短时间变长，我们必须破坏**所有** $1$ 到 $n$ 的最短路径，也就是让 $G^{\prime}$ 上的 $1$ 与 $n$ 不连通，同时要求破坏的代价最小。

将代价 $c_i$ 设为 $G^{\prime}$ 的边权，问题等价于求 $G^{\prime}$ 的[最小割](https://oi-wiki.org/graph/flow/min-cut/)。根据[最大流最小割定理](https://oi-wiki.org/graph/flow/max-flow/#%E6%9C%80%E5%A4%A7%E6%B5%81%E6%9C%80%E5%B0%8F%E5%89%B2%E5%AE%9A%E7%90%86)，只需求 $G^{\prime}$ 上的最大流。

$G^{\prime}$ 的构建很简单。先求出 $1$ 到其它点的最短路 $d$，然后对于原图 $G$ 上的边权（时间）为 $t$ 的边 $\langle x,y\rangle$，若 $d_y = d_x + t$，就说明该边属于某条最短路径，将其加入 $G^{\prime}$ 即可。

参考实现（`Dijkstra`+`Dinic`）：

```cpp
struct Dinic {
    #define DINIC_INF 3e18
    int n, m, s, t;
    std::vector<int>& head, ver, nxt; std::vector<ll>& edge;
    std::vector<int> dep, cur;
    Dinic(int _n, int _m, int _s, int _t, std::vector<int>& _head, std::vector<int>& _ver, std::vector<int>& _nxt, std::vector<ll>& _edge)
        : n(_n), m(_m), s(_s), t(_t), head(_head), ver(_ver), nxt(_nxt), edge(_edge) {
        dep.resize(n+1); 
        cur.resize(n+1);
    }
    bool bfs(){
        dep.assign(n+1, -1);
        memcpy(cur.data(), head.data(), sizeof(int) * (n+1));
        std::queue<int> q; q.push(s);
        dep[s] = 0;
        while(!q.empty()){
            int x = q.front(); q.pop();
            for(int i = head[x]; i; i = nxt[i]){
                int y = ver[i]; ll z = edge[i];
                if(z > 0 and dep[y] == -1){
                    dep[y] = dep[x] + 1;
                    q.push(y);
                }
            }
        }
        return dep[t] != -1;
    }
    ll dfs(int x, ll flow){
        if(x == t) return flow;
        ll used_flow = 0;
        for(int i = cur[x]; i and flow; i = nxt[i]){
            cur[x] = i;
            int y = ver[i]; ll z = edge[i];
            if(z > 0 and dep[y] == dep[x] + 1){
                ll pushed = dfs(y, min(flow, z));
                if(pushed > 0){
                    edge[i] -= pushed;
                    edge[i^1] += pushed;
                    flow -= pushed;
                    used_flow += pushed;
                }
            }
        }
        return used_flow;
    }
    ll maxflow(){
        ll res = 0;
        while(bfs()) res += dfs(s, DINIC_INF);
        return res;
    }
    #undef DINIC_INF
};

struct Edge {
    int x, y;
    ll t, c;
};

void solve(){
    int n = read(), m = read();

    const ll inf = 1145141919810LL;
    std::vector<std::vector<std::tuple<int, ll, ll>>> adj(n+1);
    std::vector<Edge> e;
    for(int i = 1; i <= m; ++i){
        int x = read(), y = read(); ll t = read(), c = read();
        adj[x].emplace_back(y, t, c);
        adj[y].emplace_back(x, t, c);
        e.push_back({x, y, t, c});
        e.push_back({y, x, t, c});
    }
    std::vector<ll> d(n+1, inf);

    auto dijkstra = [&](int s) -> void {
        d[s] = 0;
        std::vector<bool> v(n+1);
        std::priority_queue<std::pair<ll, int>> q;
        q.emplace(0, s);
        while(q.size()){
            int x = q.top().second; q.pop();
            if(v[x]) continue; v[x] = 1;
            for(auto& [y, t, c] : adj[x]){
                if(d[y] > d[x] + t){
                    d[y] = d[x] + t;
                    q.emplace(-d[y], y);
                }
            }
        }
    }; dijkstra(1);
    int tot = 1;
    std::vector<int> head(n+1), ver((m+1) << 1), nxt((m+1) << 1);
    std::vector<ll> edge((m+1) << 1);
    auto add = [&](int x, int y, ll z) -> void {
        ver[++tot] = y, edge[tot] = z, nxt[tot] = head[x], head[x] = tot;
    };

    for(auto& [x, y, t, c] : e){
        if(d[y] == d[x] + t){
            add(x, y, c);
            add(y, x, 0);
        }
    }

    Dinic dinic(n, tot, 1, n, head, ver, nxt, edge);
    printf("%lld\n%lld\n", d[n], dinic.maxflow());
}
```
