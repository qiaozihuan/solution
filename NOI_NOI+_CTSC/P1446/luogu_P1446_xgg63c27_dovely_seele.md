Burnside 经典老题，怎么感觉好多题解写的是错的啊？

题目里的“保证任意多次洗牌都可用这 $m$ 种洗牌法中的一种代替，且对每种洗牌法，都存在一种洗牌法使得能回到原状态。”这句话有点绕。其实前者意思就是题目给出的置换不管怎么复合，结果都还在集合里（包括恒等置换），换言之满足封闭性。后者是说任何一个置换的逆元也在集合里。所以题目给的置换集合（包括恒等置换）构成一个群。

题目问的是本质不同的染色方案个数，这个很明显是 Burnside 引理该干的事。Burnside 引理：本质不同的染色方案个数等于群中每个置换（包括恒等置换）的不动点个数的平均值。不动点就是经过一次置换之后和原来一样的染色方案。

显然如果把每个置换拆成若干个循环的循环移位，那么一个染色方案是不动点，当且仅当每个循环中的颜色全部都是相同的。那么求一个置换有多少个不动点的问题就变成了：把一些有标号的数（每个循环的长度）分为三个集合（三种颜色），使第一个集合的和为 $S_r$，第二个集合的和为 $S_g$，第三个集合……既然前两个已经确定了那剩下的就是第三个集合了。求方案数。

数据范围很小，可以想到直接进行一个三维 dp。状态定义：$dp_{i,j,k}$ 为考虑前 $i$ 个数，第一个集合总和为 $j$，第二个集合总和为 $k$ 的方案数。第三个集合不需要考虑了，因为前两个确定了第三个自然也就确定了。转移显然。因为要 dp 多次，所以别忘了清空。

代码是我早年写的，所以可能比较奇怪。

```
#include <iostream>
using namespace std;
int perm[65], v[65], dp[65][65][65]; long long vis;

int qp(int n, int m, int p) {
    int ans = 1, base = n;
    while (m) {
        if (m & 1) (ans *= base) %= p;
        (base *= base) %= p; m >>= 1;
    }
    return ans;
}

int main() {
    int r, g, b, m, p, z, summ=0, summ2;
    cin >> r >> g >> b >> m >> p;
    for (int t=1; t<=m+1; t++) {
        vis = 0; z = 1; summ2 = 0;
        for (int i=1; i<=r+g+b; i++) if (t <= m) cin >> perm[i];
                                     else perm[i] = i;
        for (int i=1; i<=r+g+b; i++) {
            int x = i; v[z] = 0;
            while (!(vis & (1ll << x))) {vis |= 1ll << x; v[z]++; x = perm[x];}
            if (v[z]) z++;
        }
        dp[0][0][0] = 1;
        for (int i=1; i<z; i++) {
            summ2 += v[i];
            for (int j=0; j<=r; j++) {
                for (int k=0; k<=g; k++) {
                    int l = summ2 - j - k;
                    dp[i][j][k] = 0;
                    if (l > b || l < 0) continue;
                    if (j - v[i] >= 0) dp[i][j][k] += dp[i-1][j-v[i]][k];
                    if (dp[i][j][k] >= p) dp[i][j][k] -= p;
                    if (k - v[i] >= 0) dp[i][j][k] += dp[i-1][j][k-v[i]];
                    if (dp[i][j][k] >= p) dp[i][j][k] -= p;
                    dp[i][j][k] += dp[i-1][j][k];
                    if (dp[i][j][k] >= p) dp[i][j][k] -= p;
                }
            }
        }
        summ += dp[z-1][r][g];
        if (summ >= p) summ -= p;
    }
    cout << (summ * qp(m + 1, p - 2, p)) % p;
    return 0;
}
```
