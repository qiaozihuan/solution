## 分析

问题可以转化成求选不超过 $j$ 条点不交的链，使得边权和最大。

先给树做一个长链剖分。

考虑反悔贪心维护。加入一条链，因为进行的长链剖分，所以这条链上所有点都还没被选过。因为是长链，所以链内部一定是最优的，唯一可以改变的只有链头 $x$ 和 $fa_{x}$ 之间的边。即将 $fa_x$ 原本原本连的儿子 $v$ 替换成 $x$。这样的贡献是 $\max(0,-w_{v,fa_x} + w_{x,fa_x}) + val$，其中 $val$ 为这条链的边权和。

相当于是维护上面式子的最大值。

可以直接维护 $fa_{x}$ 相同的链加入的相对先后顺序。枚举 $fa_x = u$，首先最先加入的一定是 $u$ 对应的长链。

将 $u$ 的儿子按照 $w_{v,u}$ 从小到大排序，设这一次加入的儿子为 $v$。考虑下一次加入的儿子 $v'$ 的贡献：

1. $v'$ 排在 $v$ 前面。贡献为 $val_{v'}$。即 $v'$ 所属链的边权和。
2. $v'$ 排在 $v$ 后面。贡献为 $val_{v'}+ w_{v',u}-w_{v,u}$。

维护一下前缀 $val_{v'}$ 最大值和后缀 $val_{v'}+w_{v',u}$ 最大值即可。因为带单点修改（将已经选的点删掉），所以需要线段树。（实际上可以直接维护 $val_{v'}$ 和 $val_{v'}+w_{v',u}$ 的最大值，不难发现下一次加入的儿子一定是其中之一）。

那么可以维护出加入一条链后下一次可能加入的兄弟链编号与这些兄弟链的贡献。拿个优先队列维护贡献最大的那个即可。整体时间复杂度 $O(n\log n)$。

## 代码

```cpp
const int N = 5e5 + 10;
int n, k;
vector<pii> e[N];
int val[N], cnt;
int bel[N], nxt[N], vis[N];
priority_queue<pii> q;
priority_queue<pii> Q[2][N];
int res;
int W[N], fu[N];

il void dfs(int u, int fa){
    fu[u] = fa;
    int Id = 0, w_ = 0;
    for(auto [v, w]: e[u]) if(v != fa){
        dfs(v, u);
        if(val[bel[v]] + w > val[bel[Id]] + w_){
            Id = v, w_ = w;
        }
    }
    if(! Id) bel[u] = cnt;
    else{
        W[u] = w_;
        nxt[u] = Id;
        bel[u] = bel[Id];
        val[bel[u]] += w_;
        for(auto [v, w]: e[u]) if(v != fa && v != Id){
            Q[0][u].push({val[bel[v]], v});
            Q[1][u].push({val[bel[v]] + w, v});
            q.push({val[bel[v]], v});
        }
    }
    return ;
}
il void upd(int u, int fa){
    if(!u) return ;
    vis[u] = 1;
    while(!Q[0][fa].empty() && vis[Q[0][fa].top().y]) Q[0][fa].pop();
    while(!Q[1][fa].empty() && vis[Q[1][fa].top().y]) Q[1][fa].pop();
    int val1 = (Q[0][fa].empty() ? 0 : Q[0][fa].top().x);
    int val2 = (Q[1][fa].empty() ? 0 : Q[1][fa].top().x);
    if(val1 > 0 || (val2 - W[fa]) > 0){
        if(val1 >= val2 - W[fa]){
            q.push(Q[0][fa].top());
            Q[0][fa].pop();
        }
        else{
            q.push({Q[1][fa].top().x - W[fa], Q[1][fa].top().y});
            Q[1][fa].pop();
        }
    }
    upd(nxt[u], u);
    return ;
}

il void solve(){ 
    n = rd, k = rd;
    int sum = 0;
    UU(i, 1, n){
        int u = rd, v = rd, w = rd;
        sum += 2 * w;
        e[u].push_back({v, w});
        e[v].push_back({u, w});
    }
    dfs(1, 0); q.push({val[bel[1]], 1});
    U(j, 1, k){
        while(!q.empty() && vis[q.top().y]) q.pop();
        if(q.empty()) cout << sum - res << "\n";
        else{
            pii x = q.top(); q.pop();
            res += x.x;
            W[fu[x.y]] = x.x + W[fu[x.y]] - val[bel[x.y]];
            upd(x.y, fu[x.y]);
            cout << sum - res << "\n";
        }
    }
	return ;
}
```
