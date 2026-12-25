感觉我的做法有点唐了……

## 思路
容易发现在这棵三叉树上，对于每一个点 $x$ 及其父亲 $f$，有 $a_f=\displaystyle\lfloor\frac{a_x}{3}\rfloor$，也就是 $a_x$ 的三进制表示去掉末位。

所以不妨设走 $d$ 步到达的点的权值的三进制表示从低到高依次为 $x_1,x_2,\dots,x_d$，可以发现总权值即为 $k=(x_dx_{d-1}\dots x_1)_3+(x_dx_{d-1}\dots x_2)_3+\dots+(x_dx_{d-1})_3+(x_d)_3$。

对每一位分别计算贡献，上式也可以写为：

$$k=\sum_{i=1}^dx_i\times\frac{3^i-1}{2}=\frac{1}{2}(\sum_{i=1}^d3^i x_i-\sum_{i=1}^dx_i)$$

其中应用了等比数列求和公式 $\displaystyle\sum_{j=0}^{i-1}3^j=\frac{3^i-1}{2}$。

如果我们移项，可以得到：

$$\sum_{i=1}^d3^i x_i=2k+\sum_{i=1}^dx_i$$

所以，把 $k$ 乘 $2$，再加上终点权值数位和 $S=\sum_{i=1}^dx_i$，就可以得到终点权值三进制表示左移一位的结果。

很容易设计出一个 DP 状态：$f_{i,t,k,j}$ 表示处理了 $k$ 的 $0$ 到 $i$ 位，枚举的数位和 $S$ 为 $t$，当前已计算的 $2k+S$ 的数位和为 $k$，向下一位进位为 $j$。

转移直接枚举 $k$ 的这一位填什么即可。状态数为 $O(d^3)$，其中，可以发现进位数 $j$ 最多为 $2$。

无法通过，考虑优化。注意到数为和 $S$ 对 $2k+S$ 的当前位结果，只有在 $0\le i\le \log_3 S$ 时才有影响。而 $\log_3 S\le \log_3 2n$，最多只到 $i=7$。所以这一个 DP 只用做到第 $7$ 位就够了。

接下来的 DP 过程中，我们根本不关心 $t$ 和 $k$ 各是多少，我们只关心 $t-k$ 最终要变成 $0$。设计新状态：$dp_{i,t',j}$，其中 $t'=t-k$，表示枚举的数位和减去当前已处理的数位和，$j$ 仍表示进位。

这样最终答案即为 $dp_{d,0,0}$（注意要把 $k$ 的第 $d$ 位补成 $0$ 并 DP 到第 $d$ 位）。时间复杂度为 $O(d^2\log d)$。

## 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

const int maxn = 2100, p = 1e9 + 7;

char s[maxn];
int f[2][maxn << 1][20][5], dp[2][maxn << 1][5], pw[maxn];

int main(){
    int n;
    scanf("%d %s", &n, s);
    pw[0] = 1;
    for(int i = 1; i <= n; i ++) pw[i] = pw[i - 1] * 3ll % p;
    for(int i = 0; i < n; i ++) if(i < n - i - 1) swap(s[i], s[n - i - 1]);
    int u = 0;
    s[n] = '0';
    for(int t = 0; t <= n * 2; t ++) f[0][t][0][0] = 1;
    for(int i = 0; i <= n; i ++){
        int b0, b1;
        if(s[i] == '?') b0 = 0, b1 = 2;
        else b0 = b1 = s[i] - 48;
        u ^= 1;
        if(i <= 7){
            for(int t = 0; t <= n * 2; t ++) for(int k = 0; k <= 14; k ++) for(int j = 0; j <= 2; j ++) f[u][t][k][j] = 0;
            for(int t = 0; t <= n * 2; t ++){
                for(int k = 0; k <= 14; k ++){
                    for(int j = 0; j <= 2; j ++){
                        if(!f[u ^ 1][t][k][j]) continue;
                        for(int b = b0; b <= b1; b ++){
                            int tt = t;
                            for(int x = 1; x <= i; x ++) tt /= 3;
                            int now = b * 2 + tt % 3 + j;
                            if(i == 0 && now % 3 != 0) continue;
                            if(k + now % 3 <= 14) f[u][t][k + now % 3][now / 3] = (f[u][t][k + now % 3][now / 3] + f[u ^ 1][t][k][j]) % p;
                        }
                    }
                }
            }
        }else{
            for(int t = 0; t <= n * 2; t ++) for(int j = 0; j <= 2; j ++) dp[u][t][j] = 0;
            for(int t = 0; t <= n * 2; t ++){
                for(int j = 0; j <= 2; j ++){
                    if(!dp[u ^ 1][t][j]) continue;
                    for(int b = b0; b <= b1; b ++){
                        int now = b * 2 + j, tp = t - now % 3;
                        if(tp >= 0 && tp <= n * 2) dp[u][tp][now / 3] = (dp[u][tp][now / 3] + dp[u ^ 1][t][j]) % p;
                    }
                }
            }
        }
        if(i == min(n, 7)){
            for(int t = 0; t <= n * 2; t ++) for(int k = 0; k <= 14; k ++) for(int j = 0; j <= 2; j ++) dp[u][t - k][j] = (dp[u][t - k][j] + f[u][t][k][j]) % p;
        }
    }
    printf("%d\n", dp[u][0][0]);
    return 0;
}
```
