## 分析

P15869  + CF547D 属于是。

考虑一个点的所有边两两配对。显然尽量 $(2,2),(1,1)$ 配对就这么配。最后只会是剩下一个 $1$ 或剩下 $(2,1)$。前一种情况的点用一个大虚点连起来让它们度数变成偶数，后一种直接配对。

最后跑一遍欧拉回路，怎么走的边就怎么定向。时间复杂度 $O(n+m)$。


## 代码

```cpp
const int N = 6e6 + 10;
int n, m;
vector<pii> e[N][3];
struct Node{
    int u, v, w;
} E[N];
int to[N];
bool vis[N];

il void dfs(int u, int lst){
    while(!e[u][1].empty() && vis[e[u][1].back().y]) e[u][1].pop_back();
    while(!e[u][2].empty() && vis[e[u][2].back().y]) e[u][2].pop_back();
    if(lst == 1){
        if(!e[u][1].empty()){
            auto [v, id] = e[u][1].back(); e[u][1].pop_back();
            to[id] = v;
            vis[id] = 1;
            dfs(v, 1);
        }
    }
    else if(lst == 2){
        if(!e[u][2].empty()){
            auto [v, id] = e[u][2].back(); e[u][2].pop_back();
            to[id] = v;
            vis[id] = 1;
            dfs(v, 2);
        }
    }
    while(e[u][1].size() >= 1){
        auto [v, id] = e[u][1].back(); e[u][1].pop_back();
        if(vis[id]) continue;
        to[id] = v;
        vis[id] = 1;
        dfs(v, 1);
    }
    while(e[u][2].size() >= 1){
        auto [v, id] = e[u][2].back(); e[u][2].pop_back();
        if(vis[id]) continue;
        to[id] = v;
        vis[id] = 1;
        dfs(v, 2);
    }
    return ;
}

il void solve(){ 
    n = rd, m = rd;
    U(i, 1, m){
        int u = rd, v = rd, w = rd;
        E[i] = {u, v, w};
        e[u][w].push_back({v, i});
        e[v][w].push_back({u, i});
    }
    U(u, 1, n) if((e[u][1].size() + e[u][2].size()) & 1){
        e[u][1].push_back({0, m + u});
        e[0][1].push_back({u, m + u});
    }
    dfs(1, -1);
    U(i, 1, m){
        if(to[i] == E[i].v) cout << 1;
        else cout << 0;
    }
	return ;
}
```
