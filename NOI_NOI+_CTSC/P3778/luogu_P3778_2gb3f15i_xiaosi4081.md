:::info[题意]{open}

有 $N$ 个集市和 $M$ 条有向道路，每条道路有通行时间。集市中有 $K$ 种商品，每个集市对每种商品都有独立的买入价和卖出价，部分商品可能无法交易。

你带着一个最多容纳一种商品的背包，从某个集市出发，沿道路经过若干集市，最终回到出发点。途中可以自由买卖商品，也可以重复经过集市和道路。定义效率为 $\dfrac{获得利润}{路程}$，求最大效率。

:::

套路地考虑分数规划。二分 $x$ 表示答案大于等于 $x$。考虑一条路径实际上就是从出发点开始买一个东西，走到一个地方卖出后可以再买一个东西（不买视为购买价值 $0$ 元的商品）再走到下一个位置，一直走回来。

设 $d_{u, v}$ 表示 $u, v$ 路程，$w_{u, v}$ 表示在 $u$ 买入 $v$ 卖出能得到的最大利润，这个可以 $O(n^2k)$ 求。

那么问题转化成找到一条路径 $r_1, r_2, r_3, \cdots, r_t$ 满足 $\dfrac{\sum w_{r_{i}, r_{i+1}}}{\sum d_{r_{i}, r_{i+1}}} \geq x$，且 $r_t = r_1$。分数规划转为 $\sum w_{r_i, r_{i+1}} -xd_{r_i, r_{i+1}} \geq 0$，设 $l_{u, v} = w_{u, v}-xd_{u, v}$，则要找一条正环，直接 floyd 即可。

:::success[AC code]
```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 105, K = 1005, inf = 1e9;
int n, m, k;
int vl[N][K], vr[N][K], mxv[N][N], dis[N][N];
int v[N][N];
bool chk(int V){
    for(int i = 1; i <= n; i++){
        for(int j = 1; j <= n; j++) if(dis[i][j] != inf){
            v[i][j] = mxv[i][j]-dis[i][j]*V;
        } else v[i][j] = -inf*inf;
    }
    for(int k = 1; k <= n; k++){
        for(int i = 1; i <= n; i++){
            for(int j = 1; j <= n; j++){
                v[i][j] = max(v[i][j], v[i][k]+v[k][j]);
                v[i][j] = min(v[i][j], inf);
            }
        }
    }
    for(int i = 1; i <= n; i++){
        for(int j = 1; j <= n; j++) if(i != j){
            if(v[i][j]+v[j][i] >= 0) return 1;
        }
    } return 0;
}
signed main(){
    cin >> n >> m >> k;
    for(int i = 1; i <= n; i++){
        for(int j = 1; j <= k; j++){
            cin >> vl[i][j] >> vr[i][j];
        }
    }
    for(int i = 1; i <= n; i++){
        for(int j = 1; j <= n; j++){
            for(int t = 1; t <= k; t++) if(vl[i][t] != -1 && vr[j][t] != -1){
                mxv[i][j] = max(mxv[i][j], vr[j][t]-vl[i][t]);
            }
        }
    }
    for(int i = 1; i <= n; i++) for(int j = 1; j <= n; j++) dis[i][j] = inf;
    for(int i = 1; i <= m; i++){
        int u, v, w; cin >> u >> v >> w;
        dis[u][v] = min(dis[u][v], w);
    }
    for(int k = 1; k <= n; k++){
        for(int i = 1; i <= n; i++){
            for(int j = 1; j <= n; j++){
                dis[i][j] = min(dis[i][k]+dis[k][j], dis[i][j]);
            }
        }
    }
    int l = 0, r = 1e9, ans = 0;
    while(l <= r){
        int m = l+r>>1;
        if(chk(m)) l = m+1, ans = m;
        else r = m-1;
    } cout << ans;
    return 0;
}
```
:::
