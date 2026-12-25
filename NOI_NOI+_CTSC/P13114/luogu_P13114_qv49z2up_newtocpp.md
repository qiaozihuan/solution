### 题意
有一个 $n\times m$ 的网格，两个玩家轮流往格子里放细菌，细菌可以选择向上下或者向左右一直扩散，直到碰到其他细菌时停止，碰到一些特定的格子会输。求先手第一步有多少种放细菌的方法能赢。

***
考虑左上角为 $(i_1, j_1)$，右下角为 $(i_2, j_2)$ 的子矩阵，观察到合法地放一次细菌相当于删掉子矩阵这一行或者这一列，然后使原矩阵分裂成两个矩阵。

看到 $n,m\le15$ 可以考虑dp。

设 $f_{i_1,j_1,i_2,j_2}$ 为左上角是 $(i_1, j_1)$ 右下角是 $(i_2, j_2)$ 的子矩阵的SG值。

对于每个子矩阵，枚举删掉哪一行或者哪一列，不能碰到放射性的格子，从分裂成的两个子矩阵转移。

每一个格子上下左右走到的第一个放射性的格子可以预处理得到。

最后直接枚举第一步放的细菌统计。

复杂度 $O(Tn^2m^2(n + m))$。

Code

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 20;
int T, n, m, l[N][N], r[N][N], u[N][N], d[N][N];
bool rad[N][N];
ll f[N][N][N][N];
int main()
{
    scanf("%d", &T);
    for(int TT = 1; TT <= T; TT++)
    {
        memset(f, 0, sizeof(f));
        scanf("%d %d", &n, &m);
        for(int i = 1; i <= n; i++)
        {
            getchar();
            for(int j = 1; j <= m; j++) rad[i][j] = getchar() == '#';
        }
        for(int i = 1; i <= n; i++)
        {
            for(int j = 1; j <= m; j++)
            {
                int z = i;
                while(z <= n && !rad[z][j]) ++z;
                d[i][j] = z;

                z = i;
                while(z && !rad[z][j]) --z;
                u[i][j] = z;

                z = j;
                while(z <= m && !rad[i][z]) ++z;
                r[i][j] = z;

                z = j;
                while(z && !rad[i][z]) --z;
                l[i][j] = z;
            }
        }
        for(int i1 = n; i1 >= 1; i1--)
        {
            for(int j1 = m; j1 >= 1; j1--)
            {
                for(int i2 = i1; i2 <= n; i2++)
                {
                    for(int j2 = j1; j2 <= m; j2++)
                    {
                        set<int> s;
                        for(int i = i1; i <= i2; i++) //删行
                        {
                            if(r[i][j1] <= j2) continue;
                            s.insert(f[i1][j1][i - 1][j2] ^ f[i + 1][j1][i2][j2]);
                        }
                        for(int j = j1; j <= j2; j++) //删列
                        {
                            if(d[i1][j] <= i2) continue;
                            s.insert(f[i1][j1][i2][j - 1] ^ f[i1][j + 1][i2][j2]);
                        }
                        for(int i = 0; i <= n + m; i++) //mex
                        {
                            if(!s.count(i))
                            {
                                f[i1][j1][i2][j2] = i;
                                break;
                            }
                        }
                    }
                }
            }
        }
        if(!f[1][1][n][m]) printf("Case #%d: 0\n", TT);
        else
        {
            int ans = 0;
            for(int i = 1; i <= n; i++)
            {
                for(int j = 1; j <= m; j++)
                {
                    if(!u[i][j] && d[i][j] > n && !(f[1][1][n][j - 1] ^ f[1][j + 1][n][m])) ++ans;
                    if(!l[i][j] && r[i][j] > m && !(f[1][1][i - 1][m] ^ f[i + 1][1][n][m])) ++ans;
                }
            }
            printf("Case #%d: %d\n", TT, ans);
        }
    }
    return 0;
}
```
