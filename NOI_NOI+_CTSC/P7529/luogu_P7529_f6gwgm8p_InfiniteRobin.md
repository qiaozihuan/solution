## 分析
好题。

首先分析怎样的排列才满足这个每次加边只加 $3$ 条边的性质。

先看前三个点，这三个点构成一个三角形。然后加入第 $4$ 个，发现这个点只有可能在原三角形内部，或者是，新加点与原来的某两个点组成的新三角形可以包住剩下那个点。

第一种情况，最外面的大三角形不变；第二种情况，最外面的三角形扩大。

于是发现这个加点其实只与最外面的大三角形有关，考虑以这个为状态进行 DP。

设 $dp_{l,i,j,k}$ 为当前已经加入了 $l$ 个点，而且最外围的大三角形的顶点是 $i, j, k$。

记 $cnt_{i,j,k}$ 为 $i,j,k$ 三个点构成的三角形内部的点的数量。

考虑上一个加进来的点是什么：

- 如果这个点是 $i, j, k$ 其中一个，那么最后一步，一定是拓展大三角形，那么此时枚举上一步的大三角形，上一个点 $p$ 一定要在 $i, j, k$ 内部，直接转移即可：
   $$dp_{l,i,j,k} = \sum_p dp_{l - 1, i,j,p} + dp_{l - 1, i,k,p} + dp_{l - 1, j,k,p}$$
- 否则，这个最后一个点一定是大三角内部的某一个点，对大三角形无影响，那么可以从还没加进来的，大三角形内部的点里随便挑一个加进来，就可以了：
  $$dp_{l,i,j,k} = dp_{l - 1,i,j,k} \times (cnt_{i,j,k} - l + 4)$$
  
细节上：
- $dp_{l,i,j,k}$ 这个 $i,j,k$ 三个点不钦定在排列中的顺序可以减小常数。
- 判断点是否在三角形内部，可以利用叉乘，也可以用点乘判断夹角大小。

时间复杂度 $\mathcal{O}(n^5)$，常数小可过。

---

## Code

:::success[[Code](https://www.bilibili.com/video/BV18TQPBRE7d)]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e2, M = 1e9 + 7;

int n;
struct point{
    int x, y;
    point operator - (const point &p) const{
        return {x - p.x, y - p.y};
    }
}a[N];
ll dp[N][N][N][N];
int cnt[N][N][N];

int cross(point p, point q){
    return p.x * q.y - p.y * q.x;
}
bool check(point a, point b, point c, point d){
    int x = cross(b - a, d - a);
    int y = cross(c - b, d - b);
    int z = cross(a - c, d - c);
    if(x > 0 && y > 0 && z > 0) return 1;
    if(x < 0 && y < 0 && z < 0) return 1;
    return 0;
}
int calc(int l, int x, int y, int z){
    int f = min({x, y, z});
    int t = max({x, y, z});
    int s = x + y + z - f - t;
    return dp[l][f][s][t];
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);

    cin >>n;
    for(int i = 1; i <= n; i ++){
        cin >>a[i].x>>a[i].y;
    }
    for(int i = 1; i <= n; i ++){
        for(int j = i + 1; j <= n; j ++){
            for(int k = j + 1; k <= n; k ++){
                dp[3][i][j][k] = 6;
                for(int p = 1; p <= n; p ++){
                    if(i == p || j == p || k == p) continue;
                    if(!check(a[i], a[j], a[k], a[p])) continue;
                    cnt[i][j][k] ++;
                }
            }
        }
    }
    ll ans = 0;
    for(int l = 4; l <= n; l ++){
        for(int i = 1; i <= n; i ++){
            for(int j = i + 1; j <= n; j ++){
                for(int k = j + 1; k <= n; k ++){
                    if(cnt[i][j][k] + 4 >= l){
                        dp[l][i][j][k] = (dp[l - 1][i][j][k] * (cnt[i][j][k] + 4 - l) % M) % M;
                    }
                    for(int p = 1; p <= n; p ++){
                        if(p == i || p == j || p == k) continue;
                        if(!check(a[i], a[j], a[k], a[p])) continue;
                        dp[l][i][j][k] = (dp[l][i][j][k] + calc(l - 1, i, j, p) + calc(l - 1, j, k, p) + calc(l - 1, i, k, p)) % M;
                    }
                    if(l == n) ans = (ans + dp[l][i][j][k]) % M;
                }
            }
        }
    }
    cout <<ans;

    return 0;
}
```

:::
