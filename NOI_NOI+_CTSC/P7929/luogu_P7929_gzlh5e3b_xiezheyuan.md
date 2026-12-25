## 思路

模拟赛的题，切了开心。

将基环树的环断掉，先跑树形 dp，再跑环上 dp。

考虑树的情况，设 $f(i,0/1,0/1)$ 表示考虑到点 $i$ 的子树，$i$ 是否被染色，$i$ 的父亲是否被染色，求最少染色数量。

$$
\begin{aligned}
&f(i,0,0)=\sum_{v\in\text{son}(u)}f(v,0,0) - \max_{v\in \text{son}(u)} f(v,1,0)-f(v,0,0)\\
&f(i,0,1)=\sum_{v\in\text{son}(u)}f(v,0,0)\\
&f(i,1,0)=1+\sum_{v\in\text{son}(u)}f(v,0,1) - \max_{v\in \text{son}(u)} f(v,1,1)-f(v,0,1)\\
&f(i,1,1)=1+\sum_{v\in\text{son}(u)}f(v,0,1)\\
\end{aligned}
$$

注意对于叶子结点 $i$（包括单个根节点），有：

$$
\begin{aligned}
&f(0,0)=+\infty\\
&f(0,1)=0\\
&f(1,0)=+\infty\\
&f(1,1)=1
\end{aligned}
$$

考虑在环上 dp，环的最大不同是选定的起点和终点之间有一条边。

不过我们可以改为在序列上 dp，然后考虑怎样计算贡献？假设环的编号为 $1,2,\cdots,K$。

任意选择两个环上相邻点作为 dp 的起点和终点，比如 $1$ 和 $K$。枚举起点终点的染色状态，然后转移，转移完成后用终点合法的贡献去更新答案。

设 $g(i,0/1,0/1,0/1)$ 表示第 $i$ 个点，自己有没有被染色，左边（指 $i-1$）有没有被染色，儿子有没有被染色。

$$
\begin{aligned}
&g(i,0,0,0)=\min(g(i-1,0,0,1),g(i-1,0,1,0))+f(i,0,1)\\
&g(i,0,0,1)=\min(g(i-1,0,0,1),g(i-1,0,1,0))+f(i,0,0)\\
&g(i,0,1,0)=\min(g(i-1,1,1,0),g(i-1,1,0,1))+f(i,0,1)\\
&g(i,0,1,1)=+\infty\\
&g(i,1,0,0)=g(i-1,0,0,0)+f(i,1,1)\\
&g(i,1,0,1)=g(i-1,0,0,0)+f(i,1,0)\\
&g(i,1,1,0)=g(i-1,1,0,0)+f(i,1,1)\\
&g(i,1,1,1)=+\infty
\end{aligned}
$$

对于最后的统计答案，我们需要分四种情况讨论：

1. $1$ 不染色，$K$ 不染色。初始状态 $g(1,0,0,0)=f(1,0,1),g(1,0,0,1)=f(1,0,0)$。最终结果 $\min(g(K,0,1,0),g(K,0,0,1))$。
2. $1$ 不染色，$K$ 染色。初始状态 $g(1,0,1,0)=f(1,0,1)$，最终结果 $\min(g(K,1,1,0),g(K,1,0,1))$。
3. $1$ 染色，$K$ 不染色，初始状态 $g(1,1,0,0)=f(1,1,1),g(1,1,0,1)=f(1,1,0)$。最终结果 $g(K,0,0,0)$。
4. $1$ 染色，$K$ 染色，初始状态 $g(1,1,1,0)=f(1,1,1)$，最终结果 $g(K,1,0,0)$。

把这些情况都 dp 一遍，最后取 $\min$ 即可。

时间复杂度 $O(n)$。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 1e5 + 5;
vector<int> t[N];
int f[N][2][2], g[N][2][2][2];
bool vis[N];
int dfn[N], dfntt, ring[N], rtt, n;

void findring(int u, int fa){
    if(vis[u]){
        int beg = 0;
        for(int i=1;i<=dfntt;i++){
            if(dfn[i] == u){
                beg = i;
                break;
            }
            else vis[i] = 0;
        }
        for(int i=beg;i<=dfntt;i++) ring[++rtt] = dfn[i];
        return;
    }
    if(rtt) return;
    vis[u] = 1; dfn[++dfntt] = u;
    for(int v : t[u]){
        if(v == fa) continue;
        findring(v, u);
        if(rtt) return;
    }
    vis[u] = 0; dfntt--;
}

void dp(int u, int fa){
    if(t[u].size() == (fa ? 1 : 0)){
        //cout << "LEAF " << u << '\n';
        f[u][0][0] = INT_MAX;
        f[u][0][1] = 0;
        f[u][1][0] = INT_MAX;
        f[u][1][1] = 1;
        return;
    }
    f[u][1][1] = f[u][1][0] = 1;
    vector<int> dt1, dt2;
    for(int v : t[u]){
        if(v == fa) continue;
        dp(v, u);
        f[u][0][1] += f[v][0][0];
        f[u][1][1] += f[v][0][1];
        f[u][0][0] += f[v][0][0];
        f[u][1][0] += f[v][0][1];
        dt1.push_back(f[v][1][0] - f[v][0][0]);
        dt2.push_back(f[v][1][1] - f[v][0][1]);
    }
    f[u][0][0] += (*min_element(dt1.begin(), dt1.end()));
    f[u][1][0] += (*min_element(dt2.begin(), dt2.end()));
    // 怕溢出，就喝取min宝！
    f[u][0][1] = min(f[u][0][1], (long long)INT_MAX);
    f[u][1][1] = min(f[u][1][1], (long long)INT_MAX);
    f[u][0][0] = min(f[u][0][0], (long long)INT_MAX);
    f[u][1][0] = min(f[u][1][0], (long long)INT_MAX);
}

void standard(){
    for(int id=2;id<=rtt;id++){
        int i = ring[id], j = ring[id - 1];
        g[i][0][0][0] = min(g[j][0][0][1], g[j][0][1][0]) + f[i][0][1];
        g[i][0][0][1] = min(g[j][0][0][1], g[j][0][1][0]) + f[i][0][0];
        g[i][0][1][0] = min(g[j][1][1][0], g[j][1][0][1]) + f[i][0][1];
        g[i][0][1][1] = INT_MAX;
        g[i][1][0][0] = g[j][0][0][0] + f[i][1][1];
        g[i][1][0][1] = g[j][0][0][0] + f[i][1][0];
        g[i][1][1][0] = g[j][1][0][0] + f[i][1][1];
        g[i][1][1][1] = INT_MAX;
        for(int s=0;s<2;s++){// 怕溢出，就喝取min宝！
            for(int t=0;t<2;t++){
                for(int k=0;k<2;k++) g[i][s][t][k] = min(g[i][s][t][k], (long long)(INT_MAX));
            }
        }
    }
}

void init(){
    for(int i=0;i<2;i++){
        for(int j=0;j<2;j++){
            for(int k=0;k<2;k++) g[ring[1]][i][j][k] = INT_MAX;
        }
    }
}

int nn(){
    init();
    g[ring[1]][0][0][0] = f[ring[1]][0][1];
    g[ring[1]][0][0][1] = f[ring[1]][0][0];
    standard();
    int i = ring[rtt];
    return min(g[i][0][1][0], g[i][0][0][1]);
}

int ny(){
    init();
    g[ring[1]][0][1][0] = f[ring[1]][0][1];
    standard();
    int i = ring[rtt];
    return min(g[i][1][1][0], g[i][1][0][1]);
}

int yn(){
    init();
    g[ring[1]][1][0][0] = f[ring[1]][1][1];
    g[ring[1]][1][0][1] = f[ring[1]][1][0];
    standard();
    int i = ring[rtt];
    return g[i][0][0][0];
}

int yy(){
    init();
    g[ring[1]][1][1][0] = f[ring[1]][1][1];
    standard();
    int i = ring[rtt];
    return g[i][1][0][0];
}

signed main(){
    #ifdef LOCAL
    freopen("infer.in", "r", stdin);
    freopen("infer.out", "w", stdout);
    #endif
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n;
    for(int i=1,u,v;i<=n;i++){
        cin >> u >> v;
        t[u].push_back(v); t[v].push_back(u);
    }
    findring(1, 0);
    for(int i=1;i<=n;i++) vis[i] = 0;
    for(int i=1;i<=rtt;i++) vis[ring[i]] = 1;
    for(int i=1;i<=rtt;i++){
        vector<int> tmp;
        for(int j : t[ring[i]]){
            if(!vis[j]) tmp.push_back(j);
        }
        t[ring[i]].clear();
        for(int j : tmp){
            t[ring[i]].push_back(j);
        }
    }
    for(int i=1;i<=n;i++){
        if(vis[i]) dp(i, 0);
    }
    int ans = min({nn(), ny(), yy(), yn()});
    if(ans > n) cout << -1;
    else cout << ans;
    return 0;
}

// Written by xiezheyuan
```
