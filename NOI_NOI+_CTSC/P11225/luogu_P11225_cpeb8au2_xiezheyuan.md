## 简要题意

一个社区有 $n$ 个地点，地点间有 $m$ 条双向道路，道路有长度（边权），每个居民的速度都是一个长度单位每时刻。

其中有 $k$ 个地点为营地（关键点），第 $i$ 个营地为 $A_i$，可以容纳至多 $S_i$ 个地点的居民。

假设现在发生自然灾害，需要所有地点的居民到营地避难，你需要求出假如所有居民同时行动，至少要多少时刻？

$1\leq n\leq 10^5,n-1\leq m\leq 3\times 10^5,1\leq k\leq 17$。

## 思路

我们先二分答案 $B$，转成判定性问题。

不难想到一个二分图建模的方法，对于每一个关键点 $A_i$，拆成 $S_i$ 个点 $A_{i1},A_{i2},\cdots,A_{iS_i}$，表示第 $A_i$ 个营地分成 $S_i$ 个小部分，每个小部分可以容纳一个人。

然后对于一个关键点 $A_i$ 和一个非关键点 $j$，对于任意的 $k$，若 $\mathrm{dis}(A_i,j)\leq B$，连边 $(j,A_{ik})$。则 $B$ 合法的充要条件为这张二分图存在非关键点集到已拆点的关键点集的完美匹配。

完美匹配似乎不好处理？我们可以考虑 Hall 定理：

> Hall 婚配定理：对于一个二分图，设其左部点集为 $V_1$，右部点集为 $V_2$，且 $|V_1|\leq |V_2|$，令 $N(S)$ 表示一个点集 $S$ 的邻域（即 $S$ 中每个点的邻域点集之并）。则该二分图存在 $V_1$ 到 $V_2$ 的完美匹配（即，$V_1$ 中没有点不在匹配中）的充要条件为对于任意的 $S\subseteq V_1$，均有 $|S|\leq |N(S)|$。

如何应用 Hall 定理？枚举 $S$ 是不可行的，枚举 $N(S)$ 看上去是不可行的，实际上是可行的，因为任何一个 $S$ 的邻域虽然点可能很多，但都是包含了一些关键点拆成的所有点，可以枚举这个关键点集。

我们枚举关键点集 $T$，现在的问题就变成了最大的点集 $S$ 使得 $N(S)=T$。可以考虑高维前缀和的方法。处理出每个点的邻域状压，然后就是一个高维前缀和模板啦（如果你不会这玩意，可以看成一个状压 dp）！

至于 $\mathrm{dis}$ 信息，以每个关键点为起点跑 $k$ 遍 dijkstra 求最短路就好了。

时间复杂度 $O((nk+k2^k)\log B+nk\log n)$ 可以通过本题。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 1e5 + 5, M = 19, M_ = (1 << 17) + 5;
int n, m, k;
vector<pair<int,int> > g[N];
struct zak{
    int a, s;
} key[M];
int dis[N][M];
bool vis[N];
priority_queue<pair<int,int>, vector<pair<int,int> >, greater<pair<int,int> > > q;

void dijkstra(int id){
    fill(vis + 1, vis + n + 1, 0);
    for(int i=1;i<=n;i++) dis[i][id] = 1e18;
    dis[key[id].a][id] = 0;
    q.emplace(0, key[id].a);
    while(!q.empty()){
        int u = q.top().second; q.pop();
        if(vis[u]) continue;
        vis[u] = 1;
        for(auto [v, w] : g[u]){
            if(dis[v][id] > dis[u][id] + w){
                dis[v][id] = dis[u][id] + w;
                q.emplace(dis[v][id], v);
            }
        }
    }
}

int f[M_];

bool check(int B){
    for(int i=0;i<(1 << k);i++) f[i] = 0;
    for(int i=1;i<=n;i++){
        int tag = 0;
        for(int j=1;j<=k;j++){
            if(dis[i][j] <= B) tag |= (1 << (j - 1));
        }
        f[tag]++;
    }
    for(int i=1;i<=k;i++){
        for(int j=0;j<(1 << k);j++){
            if(j & (1 << (i - 1))) f[j] += f[j ^ (1 << (i - 1))];
        }
    }
    for(int i=0;i<(1 << k);i++){
        int val = 0;
        for(int j=1;j<=k;j++){
            if(i & (1 << (j - 1))) val += key[j].s;
        }
        if(f[i] > val) return false;
    }
    return true;
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n >> m >> k;
    for(int i=1,u,v,w;i<=m;i++){
        cin >> u >> v >> w;
        g[u].emplace_back(v, w); g[v].emplace_back(u, w);
    }
    for(int i=1;i<=k;i++){
        cin >> key[i].a >> key[i].s;
        dijkstra(i);
    }
    int L = 0, R = 1e18;
    while(L < R){
        int mid = (L + R) >> 1;
        if(check(mid)) R = mid;
        else L = mid + 1;
    }
    cout << L << '\n';
    return 0;
}

// Written by xiezheyuan
```
