### 算法分析
通过~~标签~~这是博弈论中的公平组合游戏，所以考虑 SG 函数。


> SG 定理：一个组合博弈的 SG 函数值等于其所有子游戏 SG 值的异或和。

设 $SG_{x_1,y_1,x_2,y_2}$ 表示  $x\in[x_1, x_2], y\in [y_1, y_2]$ 的矩阵的 SG 函数值。

我们发现放置一个菌落会把整个矩阵分成两个矩阵，分成两个子游戏。  
设矩阵 $A$ 在一次放置后可以把矩阵分成矩阵 $B$ 和 $C$，有转移：
$$
SG_{A} = \operatorname{mex} \{ SG_{B}\oplus SG_{C}\}
$$

这样子枚举矩阵 $O(n^4)$，枚举放置点并判断合法性 $O(n^2)$，总共 $O(n^6)$ 的时间复杂度，已经可以过了。预处理向上和向左有多少个连续空格可以做到 $O(n^5)$。

统计答案时，因为先手要让后手开始时必败，所以枚举放置点，如果子矩阵的异或和等于 $0$，则这个答案合法。
### Code

```cpp
#include<bits/stdc++.h>
#define int long long

using namespace std;

const int N = 50;
int X[N][N], Y[N][N];
int SG[N][N][N][N];
int f[N], id, ans;
int n, m, a[N][N];

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int T; cin >> T;
    while(T--) {
        cin >> n >> m;
        memset(a, 0, sizeof a);
        memset(X, 0, sizeof X);
        memset(Y, 0, sizeof Y);
        memset(SG, 0, sizeof SG);
        for(int i = 1; i <= n; i++)
            for(int j = 1; j <= m; j++) {
                char ch; cin >> ch;
                a[i][j] = (ch == '.');
                X[i][j] = a[i][j] * (X[i - 1][j] + 1);
                Y[i][j] = a[i][j] * (Y[i][j - 1] + 1);
            }
        for(int x1 = n; x1; x1--) {
            for(int y1 = m; y1; y1--) {
                for(int x2 = x1; x2 <= n; x2++) {
                    for(int y2 = y1; y2 <= m; y2++) {
                        memset(f, 0, sizeof f);
                        for(int x = x1; x <= x2; x++)
                            if(Y[x][y2] >= y2 - y1 + 1) {
                                int x3 = x - 1;
                                int x4 = x + 1;
                                int s1 = SG[x1][y1][x3][y2];
                                int s2 = SG[x4][y1][x2][y2];
                                f[s1 ^ s2] = 1;
                            } 
                        for(int y = y1; y <= y2; y++)
                            if(X[x2][y] >= x2 - x1 + 1) {
                                int y3 = y - 1;
                                int y4 = y + 1;
                                int s1 = SG[x1][y1][x2][y3];
                                int s2 = SG[x1][y4][x2][y2];
                                f[s1 ^ s2] = 1;
                            } 
                        while(f[SG[x1][y1][x2][y2]]) SG[x1][y1][x2][y2]++;
                    }
                }
            }
        }
        ans = 0;
        for(int x = 1; x <= n; x++) {
            if(Y[x][m] != m) continue;
            int x1 = x - 1;
            int x2 = x + 1;
            int s1 = SG[1][1][x1][m];
            int s2 = SG[x2][1][n][m];
            if((s1 ^ s2) == 0) ans += m;
        }
        for(int y = 1; y <= m; y++) {
            if(X[n][y] != n) continue;
            int y1 = y - 1;
            int y2 = y + 1;
            int s1 = SG[1][1][n][y1];
            int s2 = SG[1][y2][n][m];
            if((s1 ^ s2) == 0) ans += n;
        }
        cout << "Case #" << ++id << ": " << ans << '\n';
    }
}
```
