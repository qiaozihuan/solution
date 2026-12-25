很全面的一个网络流练习题。“每个同学要么选择愿意产生 $c_i$ 的不满，要么不愿意产生 $d_i$ 的不满”，这样的表达，启示我们从集合划分模型以及最小割模型这个角度思考本题。

建立源点 $s$，汇点 $t$，已经每个人对应一个点 $i$，每个组对应一个点 $g_i$。从 $s$ 向每个点 $i$ 连一条容量为 $d_i$ 的边，从每个点 $i$ 向 $t$ 连接一容量为 $c_i$ 的边。此时若网络中 $s$ 可以到达 $i$（下文称 $i\in S$），则表示一定割断了 $i\rightarrow t$ 的边，表示 $i$ 同学愿意合作。同理，若 $i$ 可以到达 $t$（下文称$i\in T$），表示 $i$ 同学不愿意合作。如果 $i$ 愿意合作且 $i$ 的合作伙伴 $j$ 不愿意，则 $i$ 会产生 $e_i$ 的不满，因此从 $i$ 向 $j$ 连一条容量为 $e_i$ 的边。也就是当 $i\in S,j\in T$ 的时候，需要花额外 $e_i$ 的代价来保证 $s$ 无法到 $t$，否则就会存在路径 $s\rightarrow i\rightarrow j\rightarrow t$。

现在考虑喜欢关系的问题。我们为每两个人增设一个点 $g_x$，表示他们合作与否。若最终 $g_i \in S$，则表示合作，否则表示不合作。但只要两人有一人不愿意，他们就无法合作。因此由 $g_x$ 向对应的两个人 $i,j$ 分别连一条容量为 $+\infin$ 的边，表示 $g_x \in S$ 而 $(i\in T$ 或 $j \in T)$ 这样的情况不能发生。若 $B$ 愿意且 $A$ 没有合作，对应 $B \in S$ 和 $g_A \in T$，需要额外 $a_i$ 代价，因此由 $B$ 向 $g_A$ 连一条容量为 $a_i$ 的边，同理由 $g_B$ 向 $A$ 连一条容量为 $b_i$ 的边。

最后在上述网络上求出最小割即可。

```c++
#include <bits/stdc++.h>
using namespace std;
namespace MF{
    #define int_64 long long
    static const int maxn = 15500;
    static const int maxm = 3e5;
    const int_64 Mxf = 1e18;
    struct E{int to, nxt;int_64 f;}e[maxm];
    int hd[maxn], cur[maxn], _te = 1;
    void add_edge(int u, int v, int_64 w){
        e[++_te] = {v, hd[u], w};hd[u] = _te;  
        e[++_te] = {u, hd[v], 0};hd[v] = _te;
    }
    int nods, s, t;
    int_64 maxf = 0;
    int d[maxn];
    bool bfs(){
        for(int i = 0;i <= nods;i++) d[i] = 0, cur[i] = hd[i];
        queue<int> q;q.push(s);d[s] = 1;
        while(!q.empty()){
            int u = q.front();q.pop();
            for(int i = hd[u];i;i = e[i].nxt){
                int v = e[i].to;
                if(e[i].f && !d[v]){
                    d[v] = d[u] + 1;
                    q.push(v);
                    if(v == t) return 1;
                }
            }
        }
        return 0;
    }
    int_64 dfs(int u, int_64 flow){
        if(u == t) return flow;
        int_64 sum = 0;
        for(int &i = cur[u];i;i = e[i].nxt){
            int v = e[i].to;
            if(e[i].f && d[v] == d[u] + 1){
                int_64 gt = dfs(v, min(e[i].f, flow));
                e[i].f -= gt, e[i ^ 1].f += gt;
                sum += gt, flow -= gt;
            }
        }
        if(!sum) d[u] = 0;
        return sum;
    }
    void dinic(){
        while(bfs()) maxf += dfs(s, Mxf);
    }
}
using namespace MF;
int n, m;
int g(int x){return (x + 1) / 2 + 2 * n;}
int main(){
    cin >> n >> m;
    nods = 3 * n + 1, s = 0, t = nods;
    for(int i = 1;i <= 2 * n;i++){
        int x, y, z;
        cin >> x >> y >> z;
        add_edge(s, i, y);
        add_edge(i, t, x);  
        add_edge(i, (i & 1) ? i + 1 : i - 1, z);
        add_edge(g(i), i, Mxf);
    } 
    for(int i = 1;i <= m;i++){
        int u, v, x, y;
        cin >> u >> v >> x >> y;
        add_edge(v, g(u), x);
        add_edge(g(v), u, y);
    }
    dinic();
    cout << maxf << endl;
}
```
