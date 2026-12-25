题目大意：给定 $3$ 个只含有英文小写字母的字符串，求公共子序列数量。

------------

子序列考虑维护子序列自动机。

因为值域是 $[0,\,25]$ 的，所以我们不用像模板题那样开个 `vector` 或者主席树就能维护子序列自动机。

令 $f_{i,\,j,\,k}$ 为第 $k$ 个字符串第 $i$ 个位置之后第一个字符与第 $i$ 个位置的字符相同的位置。求解可以倒序枚举一遍，做到 $\Theta(n|\Sigma|)$ 的复杂度。

设 $dp_{i,\,j,\,k}$ 为以到第一个字符串的第 $i$ 个位置，第二个字符串的第 $j$ 个位置和第三个字符串的第 $k$ 个位置结尾的公共子序列数。

则枚举下一个相同的字符 $c$，令 $i' \leftarrow f_{i,\,c,\,0},\,j' \leftarrow f_{j,\,c,\,1},\,k \leftarrow f_{k,\,c,\,2}$。

则有转移：$dp_{i,\,j,\,k} \leftarrow dp_{i,\,j,\,k} + dp_{i',\,j',\,k'}$。满足条件 $i',\,j',\,k' \ne 0$。

最后令 $dp_{i,\,j,\,k}$ 加上 $[i \ne 0 \wedge j \ne 0 \wedge k \ne 0]$ 即可，答案为 $dp_{0,\,0,\,0}$。

时间复杂度 $\Theta(n^3)$，实现上使用记忆化搜索。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long int ll;
const int maxn = 1e4 + 10;
int n; char a[maxn], b[maxn], c[maxn];
int f[maxn][27][3]; ll dp[155][155][155];
inline ll dfs(int x, int y, int z) {
    ll& v = dp[x][y][z];
    if (v != -1) return v; v = 0;
    for (int i = 0; i <= 25; i++) {
        int tx = f[x][i][0], ty = f[y][i][1], tz = f[z][i][2];
        if (tx && ty && tz) v = v + dfs(tx, ty, tz);
    }
    return v += (x || y || z);
}
int main() {
    memset(dp, -1, sizeof(dp));
    scanf("%s%s%s", a + 1, b + 1, c + 1); n = max({ strlen(a + 1), strlen(b + 1), strlen(c + 1) }); 
    for (int i = n; i >= 1; i--) {
        for (int j = 25; j >= 0; j--) {
            for (int k = 0; k <= 2; k++) f[i - 1][j][k] = f[i][j][k];
        }
        if (a[i] != '\0') f[i - 1][a[i] - 'a'][0] = i;
        if (b[i] != '\0') f[i - 1][b[i] - 'a'][1] = i;
        if (c[i] != '\0') f[i - 1][c[i] - 'a'][2] = i;
    }
    printf("%lld\n", dfs(0, 0, 0));
    return 0;
}
```
