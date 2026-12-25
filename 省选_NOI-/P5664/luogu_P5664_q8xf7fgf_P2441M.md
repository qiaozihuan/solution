## 题解
[原题链接](https://www.luogu.com.cn/problem/P5664)

题目差不多就是在网格里选位置的方案数。

这题主要的难度在于第三个要求是难以刻画的。所以**正难则反**，我们考虑容斥，用总方案数减去不合法的方案数。不合法的方案意味着有且仅有一列被选择的数量超过了总数量的一半。

令 $s_i=\sum_{j=1}^{m}{a_{i,j}}$，于是总方案数即为
$$
tot=\prod_{i=1}^{n}(s_i+1)-1
$$

容易想到 DP 求不合法的方案数。我们枚举被选择的数量超过了总数量一半的那一列 $c$，然后令 $f_{i,j,k}$ 表示考虑前 $i$ 行，总共选择了 $j$ 个位置，第 $c$ 列选择了 $k$ 个位置的方案数。转移时考虑当前行不选、选第 $c$ 列之外的位置或选第 $c$ 列的位置，即可得到转移方程：
$$
f_{i,j,k}=f_{i-1,j,k}+f_{i-1,j-1,k}\times(s_i-a_{i,c})+f_{i-1,j-1,k-1}\times a_{i,c}
$$

转移时注意 $j$ 和 $k$ 从 0 开始枚举。最终答案就是
$$
ans=tot-\sum_{j=1}^{n}\sum_{k=\lfloor\frac{j}{2}\rfloor +1}^{j}f_{n,j,k}
$$

时间复杂度为 $O(mn^3)$。可以拿下 84 分的高分。

考虑进一步优化。这一步是比较巧妙的：我们注意到我们只关心 $j$ 和 $k$ 的相对大小关系，并且在计算最终答案时
$$
k>\lfloor\frac{j}{2}\rfloor
\Leftrightarrow 2k-j>0
$$
所以我们无需枚举 $j$ 和 $k$ 的具体值，而是转而枚举差值 $d=2k-j$ 即可，状态转移方程只需做轻微改动：
$$
f_{i,d}=f_{i-1,d}+f_{i-1,d+1}\times(s_i-a_{i,c})+f_{i-1,d-1}\times a_{i,c}
$$

其中 $-i\leq d\leq i$。计算最终答案时减去满足 $1\leq d\leq n$ 的对应 DP 值即可。实际实现时记得给 $d$ 加上偏移量。

时间复杂度少了一个 $n$，为 $O(mn^2)$，可以通过本题。

## 代码
```cpp
#include <iostream>
#include <cstring>

using namespace std;

#define add_mod(x, v) (x) = ((ll)(x) + (v)) % MOD
#define sub_mod(x, v) (x) = (((ll)(x) - (v)) % MOD + MOD) % MOD
#define mul_mod(x, v) (x) = (1ll * (x) * (v)) % MOD
typedef long long ll;
typedef pair<int, int> pii;
const int MOD = 998244353;
const int MAX_N = 105, MAX_M = 2e3 + 5;

int n, m, a[MAX_N][MAX_M];
ll s[MAX_N], tot = 1, f[MAX_N][MAX_N << 1];

int main() {
    ios::sync_with_stdio(false); cin.tie(nullptr);
    cin >> n >> m;
    for (int i = 1; i <= n; ++i) {
        for (int j = 1; j <= m; ++j) {
            cin >> a[i][j];
            add_mod(s[i], a[i][j]);
        }
        mul_mod(tot, s[i] + 1);
    }
    sub_mod(tot, 1);
    for (int c = 1; c <= m; ++c) {
        memset(f, 0, sizeof(f));
        f[0][n] = 1;
        for (int i = 1; i <= n; ++i)
            for (int d = -i; d <= i; ++d) {
                add_mod(f[i][d + n], f[i - 1][d + n]);
                add_mod(f[i][d + n], f[i - 1][d - 1 + n] * a[i][c] % MOD);
                add_mod(f[i][d + n], f[i - 1][d + 1 + n] * (s[i] - a[i][c]) % MOD);
            }
        for (int d = 1; d <= n; ++d) sub_mod(tot, f[n][d + n]);
    }
    cout << tot << '\n';
    return 0;
}
```
