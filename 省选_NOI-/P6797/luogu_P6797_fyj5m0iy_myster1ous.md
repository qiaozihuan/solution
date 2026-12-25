题解区不是优先队列做法就是最短路大神，我补一个二维 ST 表/二维线段树做法。

首先，这肯定是一道 DP 题，状态很显然（应该不会想到什么其他的状态吧）：$\text{dp}(x,y,i)$ 表示从 $(1,1)$ 走到 $(x,y)$，其中只选 $i$ 个长方形的最小代价。为了方便后面的转移，这里定义“走到”是指走到 $(x,y)$ 的方格的边界，即还没有算 $(x,y)$ 的贡献。

答案即 $\min\{\text{dp}(n+1,m,w),\text{dp}(n,m+1,w)\}$。

从一个点怎么转移：

- 要么正常吃这个点的代价。那就是：$\text{dp}(x,y,i) \to \text{dp}(x+1,y,i)+\text{cost}(x,y)$，$\text{dp}(x,y,i) \to \text{dp}(x,y+1,i)+\text{cost}(x,y)$。
- 要么不吃这个点的代价，那就要选一个包含这个点的长方形。注意到如果选了这个长方形但是不走出这个长方形，那么一定不如直接走到边界（不走到边界，你接下来必然吃代价才能走到边界，显然不优）。

```
|--------|.
| . . . .|.
| F . . .|P
| . . . .|P
|--------|P
. P P P P .
```

如图，从 `F` 转移到 `P` 点。

于是我们就能写出一个 $\mathcal{O}(n^5)$ 的做法：

```cpp
memset(danger, 0x01, sizeof(danger));
for (int i = 1; i <= n; i++)
    for (int j = 1; j <= m; j++)
        std::cin >> danger[i][j];

for (int i = 1; i <= k; i++) {
    std::cin >> matr[i].lx >> matr[i].rx >> matr[i].ly >> matr[i].ry;

    for (int x = matr[i].lx; x <= matr[i].rx; x++)
        for (int y = matr[i].ly; y <= matr[i].ry; y++)
            contain[x][y].push_back(i);
}

for (int i = 0; i <= w; i++) {
    dp[1][1][i] = 0;
    for (int x = 1; x <= n + 1; x++)
        for (int y = 1; y <= m + 1; y++) 
            dp[x][y][i] = std::min({
                dp[x][y][i],
                dp[x - 1][y][i] + danger[x - 1][y],
                dp[x][y - 1][i] + danger[x][y - 1]
            });

    for (int x = 1; x <= n + 1; x++)
        for (int y = 1; y <= m + 1; y++) {
            for (auto id : contain[x][y]) {
                matrix rect(matr[id]);
                for (int xx = x; xx <= rect.rx; xx++)
                    dp[xx][rect.ry + 1][i + 1] = 
                        std::min(dp[xx][rect.ry + 1][i + 1], dp[x][y][i]);
                
                for (int yy = y; yy <= rect.ry; yy++)
                    dp[rect.rx + 1][yy][i + 1] = 
                        std::min(dp[rect.rx + 1][yy][i + 1], dp[x][y][i]);
            }
        }
}
```

我们发现，拼劲全力也只能将这个代码优化成 $\mathcal{O}(n^4\log n)$，好像只能将最里面的循环优化成线段树。那么考虑反着来。


```
|--------|.
| . . . .|.
| F . . .|P
| . . . .|P
|--------|P
. P P P P .
```

```
|--------|.
| F F F .|.
| F F F .|.
| F F F .|.
|--------|.
. . . P . .
```

我们将 内部点转移至边界点 的逻辑转换为 边界点从内部点转移。因为内部点是边界点的 $\mathcal{O}(n)$ 倍，而且边界点转移池子是一个矩形，很好优化，直接二维 RMQ，线段树和 ST 表均可（建议 ST 表，好写、常数小容易过）。于是我们的复杂度就成功变成了 $\mathcal{O}(n^3\log^2 n)$。可以通过本题。

喜提复杂度最劣解。但感觉应该是最好理解的思路了。

```cpp
#include <bits/stdc++.h>
#define int int64_t

const int maxn = 256;
const int maxlog = 18;

int n, m, k, w;

struct matrix {
    int lx, rx;
    int ly, ry;

    matrix(): 
        lx(0), rx(0), ly(0), ry(0) {}

    matrix(int _x, int _y, int x_, int y_):
        lx(_x), rx(x_), ly(_y), ry(y_) {}
} matr[maxn];

int danger[maxn][maxn];
int dp[maxn][maxn][maxn];
int floorlog[maxn];
int sparta[maxlog][maxlog][maxn][maxn];

std::vector<int> contain[maxn][maxn];

signed main() {
    std::cin.tie(nullptr);
    std::cin.sync_with_stdio(false);
    
    std::cin >> n >> m >> k >> w;
    
    for (int i = 1; 1 << i < maxn; i++)
        for (int j = 1 << i; j < 1 << i + 1; j++)
            floorlog[j] = i;

    memset(danger, 0x01, sizeof(danger));
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            std::cin >> danger[i][j];

    for (int i = 1; i <= k; i++) {
        std::cin >> matr[i].lx >> matr[i].rx >> matr[i].ly >> matr[i].ry;

        for (int x = matr[i].lx; x <= matr[i].rx; x++)
            contain[x][matr[i].ry + 1].push_back(i);
        
        for (int y = matr[i].ly; y <= matr[i].ry; y++)
            contain[matr[i].rx + 1][y].push_back(i);
    }

    memset(dp, 0x01, sizeof(dp));

    for (int i = 0; i <= w; i++) {
        dp[1][1][i] = 0;
        for (int x = 1; x <= n + 1; x++)
            for (int y = 1; y <= m + 1; y++) 
                dp[x][y][i] = std::min({
                    dp[x][y][i],
                    dp[x - 1][y][i] + danger[x - 1][y],
                    dp[x][y - 1][i] + danger[x][y - 1]
                });
        
        for (int xbit = 0; 1 << xbit <= n + 1; xbit++)  
            for (int ybit = 0; 1 << ybit <= m + 1; ybit++)
                for (int x = 1; x + (1 << xbit) - 1 <= n + 1; x++)
                    for (int y = 1; y + (1 << ybit) - 1 <= m + 1; y++) {
                        if (xbit) {
                            sparta[xbit][ybit][x][y] = std::min(
                                sparta[xbit - 1][ybit][x][y],
                                sparta[xbit - 1][ybit][x + (1 << xbit - 1)][y]
                            );
                        } else {
                            if (!ybit) {
                                sparta[0][0][x][y] = dp[x][y][i];
                            } else {
                                sparta[0][ybit][x][y] = std::min(
                                    sparta[0][ybit - 1][x][y],
                                    sparta[0][ybit - 1][x][y + (1 << ybit - 1)]
                                );
                            }
                        }
                    }

        for (int x = 1; x <= n + 1; x++)
            for (int y = 1; y <= m + 1; y++) {
                for (auto id : contain[x][y]) {
                    matrix rect(matr[id]);

                    int lx = rect.lx, 
                        rx = std::min(x, rect.rx);
                    int ly = rect.ly, 
                        ry = std::min(y, rect.ry);
                    
                    int kx = floorlog[rx - lx + 1];
                    int ky = floorlog[ry - ly + 1];

                    dp[x][y][i + 1] = std::min(
                        dp[x][y][i + 1],
                        std::min({
                            sparta[kx][ky][lx][ly],
                            sparta[kx][ky][rx - (1 << kx) + 1][ly],
                            sparta[kx][ky][lx][ry - (1 << ky) + 1],
                            sparta[kx][ky][rx - (1 << kx) + 1][ry - (1 << ky) + 1]
                        })
                    );
                }
            }
    }

    std::cout << std::min(dp[n + 1][m][w], dp[n][m + 1][w]) << "\n";

    return 0;
}
```
