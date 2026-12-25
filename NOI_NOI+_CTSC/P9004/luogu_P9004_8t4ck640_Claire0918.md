记 $v_{i, j}$ 表示长度为 $i$ 的排列中字典序第 $j$ 小的逆序对数量，我们惊奇地注意到
$$
v_{i + 1, j} = v_{i, ((j - 1) \bmod i) + 1} + \frac{j - 1}{i}
$$
换而言之，$\{v_{i, j}\}$ 就是 $\{v_{i - 1, j}\}$ 分别加上 $0, 1, 2 \ldots i - 1$ 之后首尾相连，从而长度为 $i + 1$ 时的合法方案是若干个长度为 $i$ 时的合法方案首尾相连，于是设 $f_{i, l, r, j}$ 表示长度为 $i$ 时选择的最大逆序对数为 $l$，最小逆序对数为 $r$，选了 $j$ 个数的方案数，转移考虑从 $0$ 到 $i - 1$ 枚举 $\{v_{i - 1}\}$ 加上的那个数 $k$，就有
$$
f_{i, l, r, j} \gets f_{i - 1, l - k, r - k, j}\\
f_{i, l, r, j} \gets f_{i, l, x, p} \times f_{i - 1, y - k, r - k, j - p}(l \geq x > y \geq r)
$$
对第二个转移中的 $x$ 应用前缀和优化即可做到 $\mathcal{O}(n^8m^2)$，应用巴雷特约减优化取模即可通过。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a))

using namespace std;

const int maxlen = (15 * 14 >> 1) + 1, maxm = 30 + 1;

int n, m, mod;
long long bar;
int f[2][maxlen][maxlen][maxm], pre1[maxlen][maxlen][maxm];

template<typename Tp_x, typename Tp_y>
inline int mod_add(Tp_x x, Tp_y y){
    return x += y, x >= mod ? x -= mod : x;
}

template<typename Tp_x, typename Tp_y>
inline int self_mod_add(Tp_x &x, Tp_y y){
    return x = mod_add(x, y);
}

template<typename Tp, typename... Arg>
inline int mod_add(Tp x, Arg ...args){
    return x += mod_add(args...), x >= mod ? x -= mod : x;
}

inline unsigned reduce_mod(unsigned long long x){
    const unsigned long long q = (__uint128_t)x * bar >> 64, r = x - q * mod;
    return r >= mod ? r - mod : r;
}

int main(){
    scanf("%d %d %d", &n, &m, &mod), f[1][0][0][1] = 1, bar = ((__uint128_t)1 << 64) / mod;
    for (int i = 1; i <= m; i++){
        printf("%d ", i == 1);
    }
    putchar('\n');
    for (int i = 2; i <= n; i++){
        mem(f[i & 1], 0);
        for (int j = 0; j < i; j++){
            for (int x = 0; x <= i * (i - 1) >> 1; x++){
                for (int y = 0; y <= i * (i - 1) >> 1; y++){
                    for (int k = 1; k <= m; k++){
                        pre1[x][y][k] = f[i & 1][x][y][k], y && self_mod_add(pre1[x][y][k], pre1[x][y - 1][k]);
                    }
                }
            }
            for (int l = 0; l <= i * (i - 1) >> 1; l++){
                for (int r = 0; r <= l; r++){
                    for (int k = 1; k <= m; k++){
                        l + j <= i * (i - 1) >> 1 && self_mod_add(f[i & 1][l + j][r + j][k], f[i & 1 ^ 1][l][r][k]);
                        if (r >= j){
                            for (int x = r - j; x < l - j; x++){
                                if (f[i & 1 ^ 1][x][r - j][k]){
                                    for (int z = 1; z + k <= m; z++){
                                        self_mod_add(f[i & 1][l][r][z + k], reduce_mod((long long)mod_add(pre1[l][l][z], mod - pre1[l][x + j][z]) * f[i & 1 ^ 1][x][r - j][k]));
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
        for (int j = 1; j <= m; j++){
            int res = 0;
            for (int l = 0; l <= i * (i - 1) >> 1; l++){
                for (int r = 0; r <= l; r++){
                    self_mod_add(res, f[i & 1][l][r][j]);
                }
            }
            printf("%d ", res);
        }
        putchar('\n');
    }

return 0;
}
```
