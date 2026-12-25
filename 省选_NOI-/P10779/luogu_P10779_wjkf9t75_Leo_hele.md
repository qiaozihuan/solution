## 广义串并联图的三个操作

去断路：删除一个度数 $\le 1$ 的点

消串联：删除一个度数 $=2$ 的点，将原来连接的两条边合并为一条

消并联：将两条重边合并成一条

## 广义串并联图

一个图是广义串并联图当且仅当改图可以通过上面三个操作删除所有点。

树、仙人掌均为广义串并联图（可以把环的割点以外的点删除，然后不断地将叶子删除）

## 例题

### [BZOJ4316 小 C 的独立集](https://www.luogu.com.cn/problem/P10779)

仙人掌很显然是广义串并联图，于是就变成了求广义串并联图的最大独立集。

对每一条边 $e=(u,v)$ 记录 $f(e)_{i,j}$ 表示“$i=1$ 则选 $u$，$j=1$ 则选 $v$”的这条边代表的结构的最大独立集，初始给的边 $f(e)_{1,1}=-\infin$，$f(e)_{i,j}=0 (i\land j=0)$

对每个点 $u$ 记 $f_{u,i}$ 表示 $u$ 所代表的结构的最大独立集（$i=1$ 则选 $u$）

#### 去断路

去 $u$，$e=(u,v)$，

$f_{v,0}\leftarrow f_{v,0}+\max(f_{u,0}+f(e)_{0,0},f_{u,1}+f(e)_{1,0})$，

$f_{v,1}\leftarrow f_{v,1}+\max(f_{u,0}+f(e)_{0,1},f_{u,1}+f(e)_{1,1})$

剩下的消串联、消并联差不多，答案为每个零度点的贡献之和，另外这道题可以用点双缩点+圆方树上DP做。
### 代码
```cpp
#define NDEBUG
#ifdef NDEBUG
#define print(...) (void)0
#else
#define print(...) printf(__VA_ARGS__)
#endif
#include<bits/extc++.h>
#define _fo(i, l, o, s, ...) for (auto i = l; o; i += (s))
#define fo(...) _fo(__VA_ARGS__, 1)
#define _up(i, l, r, s, ...) _fo(i, l, i <= r, s)
#define up(...) _up(__VA_ARGS__, 1)
#define _dn(i, l, r, s, ...) _fo(i, l, i >= r, -(s))
#define dn(...) _dn(__VA_ARGS__, 1)
using ll = long long;
using ull = unsigned long long;
using namespace std;
const int N = 5e4+5;
const int INF = 1e9;
int n, m;
struct Edge{ll w[4];};
map<int, Edge> G[N];
ll f[N][2];
bool vis[N];
void link(int u, int v, const Edge& ed){
    print("link %d %d (%d %d %d %d)\n", u, v, ed.w[0],ed.w[1],ed.w[2],ed.w[3]);
    if (u==v) f[u][0]+=ed.w[0], f[u][1]+=ed.w[3];
    else if (G[u].count(v)){
        G[u][v].w[0]+=ed.w[0], G[u][v].w[1]+=ed.w[1], G[u][v].w[2]+=ed.w[2], G[u][v].w[3]+=ed.w[3];
        G[v][u].w[0]+=ed.w[0], G[v][u].w[1]+=ed.w[2], G[v][u].w[2]+=ed.w[1], G[v][u].w[3]+=ed.w[3];
    } else {
        G[u][v] = ed;
        G[v][u].w[0]=ed.w[0], G[v][u].w[1]=ed.w[2], G[v][u].w[2]=ed.w[1], G[v][u].w[3]=ed.w[3];
    }
}
int main(){
    ios_base::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin >> n >> m;
    up (i, 1, n) f[i][1]=1;
    while (m--){
        int u, v;
        cin >> u >> v;
        if (u==v) f[u][1]=-INF;
        else G[u][v].w[3]=-INF, G[v][u].w[3]=-INF;
    }
    stack<int> q;
    up (i, 1, n) if (G[i].size()<3) q.push(i),print("push %d\n", i),vis[i]=1;
    ll ans = 0;
    while (! q.empty()){
        auto u = q.top(); q.pop();
        print("remove %d\n", u);
        for (auto &[v,ed]: G[u]) print("%d %d (%d %d %d %d)\n", u,v,ed.w[0],ed.w[1],ed.w[2],ed.w[3]);
        if (G[u].size()==0) ans += max(f[u][0],f[u][1]);
        else if (G[u].size()==1){
            int v = G[u].begin()->first; Edge& ed = G[u].begin()->second;
            f[v][0] += max(f[u][0]+ed.w[0], f[u][1]+ed.w[2]);
            f[v][1] += max(f[u][0]+ed.w[1], f[u][1]+ed.w[3]);
        } else {
            int v1 = G[u].begin()->first, v2 = G[u].rbegin()->first;
            Edge& ed1 = G[u].begin()->second, &ed2 = G[u].rbegin()->second;
            link(v1, v2, {max(ed1.w[0]+ed2.w[0]+f[u][0],ed1.w[2]+ed2.w[2]+f[u][1]),
                max(ed1.w[0]+ed2.w[1]+f[u][0],ed1.w[2]+ed2.w[3]+f[u][1]), 
                max(ed1.w[1]+ed2.w[0]+f[u][0],ed1.w[3]+ed2.w[2]+f[u][1]),
                max(ed1.w[1]+ed2.w[1]+f[u][0],ed1.w[3]+ed2.w[3]+f[u][1])});
        }
        for (auto&[v,ed]:G[u]){G[v].erase(u);
            if(!vis[v]&&G[v].size()<=2)q.push(v),
            print("push %d\n",v),vis[v]=1;}
    }
    cout << ans;
    return 0;
}
```
