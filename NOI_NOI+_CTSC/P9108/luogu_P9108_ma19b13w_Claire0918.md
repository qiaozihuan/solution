注意到题目的数据范围只给出了 $nm$，考虑 $\mathcal{O}(nm)$ 的 dp，设 $f_{i, j}$ 表示前 $i$ 列，第 $i$ 列涂色右端点是 $j$ 的方案数。

考虑转移。我们首先记第 $i - 1$ 行的涂色范围为 $[l, r]$，第 $i$ 行的涂色范围为 $[p, j]$。我们想要 $[l, r] \cap [p, j] \neq \emptyset$。我们发现这要求的充分必要条件是
$$
\begin{cases}
l \leq j\\
r \geq p\\
\end{cases}
$$

首先满足第一条，我们发现要求一个区间的左端点取 $[1, j]$，与要求其右端点取 $[m - j + 1, m]$ 是满足双射的。具体来说，左端点取 $l$ 和右端点取 $m - l + 1$ 是等价的。注意这时 $p$ 不受第 $i - 1$ 列影响，总可以取 $[1, j]$，有 $j$ 种情况，所以首个式子的贡献为 $\displaystyle \sum_{l = m - j + 1}^{m} j \times f_{i - 1, l}$。

再满足第二条，我们直接将一切 $r < p$ 的减去即可。即先选取一个 $r < j$，再选取一个 $p \in (r, j]$。后一步有 $j - r$ 种情况，所以这式子的贡献为 $\displaystyle -\sum_{r = 1}^{j - 1}(j - r) \times f_{i - 1, r}$。

综上，我们得到转移
$$
\begin{aligned}
f_{i, j}
&= \sum_{l = m - j + 1}^{m} j \times f_{i - 1, l} - \sum_{r = 1}^{j - 1} (j - r) \times f_{i - 1, r}\\
&= j\sum_{l = m - j + 1}^{m} f_{i - 1, l} - j\sum_{r = 1}^{j - 1} f_{i - 1, r} + \sum_{r = 1}^{j - 1} r \times f_{i - 1, r}
\end{aligned}
$$

这样单次转移是 $\mathcal{O}(m)$ 的，总时间复杂度达到了 $\mathcal{O}(nm^2)$，不可接受，考虑优化。

对于当前的 $i$，$\mathcal{O}(m)$ 维护 $\{f_i\}$ 的两个前缀和 $s_j = \sum_{k = 1}^{j} f_{i, k}$ 和 $t_j = \sum_{k = 1}^{j} k \times f_{i, k}$。那么式子变为
$$
\begin{aligned}
f_{i, j}
&= j\sum_{l = m - j + 1}^{m} f_{i - 1, l} - j\sum_{r = 1}^{j - 1} f_{i - 1, r} + \sum_{r = 1}^{j - 1} r \times f_{i - 1, r}\\
&= j(\sum_{l = 1}^{m} f_{i - 1, l} - \sum_{l = 1}^{m - j} f_{i - 1, l}) - j\sum_{r = 1}^{j - 1} f_{i - 1, r} + \sum_{r = 1}^{j - 1} r \times f_{i - 1, r}\\
&= j(s_m - s_{m - j}) - j \times s_{j - 1} + t_{j - 1}
\end{aligned}
$$

这时可以对于 $\mathcal{O}(n)$ 个确定的 $i$ 做到 $\mathcal{O}(m)$ 预处理，$\mathcal{O}(1)$ 单次转移，总时间复杂度 $\mathcal{O}(nm)$。

初始化 $f_{1, i} = i$ 即可。

注意使用滚动数组实现。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a));

using namespace std;

const int maxm = 1e7 + 10;

int n, m, mod, res = 0;
int f[2][maxm], pre1[maxm], pre2[maxm];

template<typename Tp_x, typename Tp_y>
inline int mod_add(Tp_x x, Tp_y y){
    x += y;
    return x >= mod ? x -= mod : x;
}

int main(){
    scanf("%d %d %d", &n, &m, &mod);
    for (int i = 1; i <= m; i++){
        f[1][i] = i;
    }
    for (int i = 2; i <= n; i++){
        for (int j = 1; j <= m; j++){
            f[i & 1][j] = 0;
        }
        for (int j = 1; j <= m; j++){
            pre1[j] = mod_add(pre1[j - 1], f[i & 1 ^ 1][j]);
            pre2[j] = mod_add(pre2[j - 1], (long long)f[i & 1 ^ 1][j] * j % mod);
        }
        for (int j = 1; j <= m; j++){
            f[i & 1][j] = mod_add((long long)j * mod_add(pre1[m], mod - pre1[m - j]) % mod, mod_add(mod - (long long)j * pre1[j - 1] % mod, pre2[j - 1]));
        }
    }
    for (int i = 1; i <= m; i++){
        res = mod_add(res, f[n & 1][i]);
    }
    printf("%d", res);

return 0;
}
```
