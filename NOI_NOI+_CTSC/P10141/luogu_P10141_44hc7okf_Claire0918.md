记 $sum_{l, r} = \sum_{i = l}^{r} s_i$。

题目的操作是合并，不难想到区间 DP。先枚举要求答案的细胞 $x$，设 $f_{l, r}$ 表示 $[l, r]$ 中细胞合并完成后编号为 $x$ 的概率。转移需要枚举分点，时间复杂度 $\mathcal{O}(n^3)$，还需要枚举 $x$，整体时间复杂度 $\mathcal{O}(n^4)$。并且转移几乎没有优化空间。

枚举 $x$ 非常不好，我们考虑将 $x$ 通过状态表示出来。具体地，我们改设 $f_{l, r}$ 表示最终剩余的细胞编号在 $[l, r]$ 的概率。那么 $x$ 的答案即可以被表示为 $f_{x, x}$。

首先有初始化 $f_{1, n} = 1$。转移时考虑枚举一个 $k \in [l, r)$，表示 $[l, r]$ 是由 $[l, k]$ 和 $[k + 1, r]$ 合并而来。如果 $sum_{l, k} > sum_{k + 1, r}$，那么 $[l, r]$ 将保留 $[l, k]$ 的答案，即 $\dfrac{f_{l, r}}{r - l} \to f_{l, k}$；否则 $[l, r]$ 将保留 $[k + 1, r]$ 的答案，即 $\dfrac{f_{l, r}}{r - l} \to f_{k + 1, r}$。我们得到了 $\mathcal{O}(n^3)$ 的刷表法转移。

考虑将刷表法转化为填表法。进行一定的移项和换元，不难得到
$$
f_{l, r} = \sum_{k = r + 1}^{n} [sum_{l, r} > sum_{r + 1, k}] \times \frac{f_{l, k}}{k - l} + \sum_{k = 1}^{l - 1} [sum_{l, r} \geq sum_{k, l - 1}] \times \frac{f_{k, r}}{r - k}
$$

对于确定的 $(l, r)$，能满足 $sum_{l, r} > sum_{r + 1, k}$ 的 $k$ 显然是一段区间，能满足 $sum_{l, r} \geq sum_{k, l - 1}$ 的 $k$ 也是一段区间。维护 $\dfrac{f_{l, k}}{k - l}$ 的后缀和和 $\dfrac{f_{k, r}}{r - k}$ 的前缀和，二分 $k$ 的上（下）界即可做到 $\mathcal{O}(n^2\log n)$ 转移。

我们又注意到对于一个确定的 $l$，随着 $r$ 减小，满足 $sum_{l, r} > sum_{r + 1, k}$ 的 $k$ 的上界减小；对于一个确定的 $r$，随着 $l$ 增加，满足 $sum_{l, r} \geq sum_{k, l - 1}$ 的 $k$ 的下界增加。考虑使用双指针，对于一个确定的 $l$ 和一个确定的 $r$ 维护一个指针，即可做到 $\mathcal{O}(n^2)$ 转移。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a));

using namespace std;

const int maxn = 5000 + 10, mod = 1e9 + 7;

int n;
int a[maxn], sum[maxn][maxn], f[maxn][maxn], pre[maxn][maxn], suf[maxn][maxn], p[maxn], q[maxn], inv[maxn];

inline long long ksm(long long a, long long b){
    long long res = 1;
    while (b){
        if (b & 1){
            res = res * a % mod;
        }
        a = a * a % mod;
        b >>= 1;
    }
    return res;
}

template<typename Tp_x, typename Tp_y>
inline int mod_add(Tp_x x, Tp_y y){
    x += y;
    return x >= mod ? x -= mod : x;
}

int main(){
    scanf("%d", &n);
    for (int i = 1; i <= n; i++){
        scanf("%d", &a[i]);
        for (int j = 1; j <= i; j++){
            sum[j][i] = sum[j][i - 1] + a[i];
        }
        inv[i] = ksm(i, mod - 2);
    }
    fill(p + 1, p + n + 1, n), fill(q + 1, q + n + 1, 1);
    f[1][n] = 1, pre[1][n] = suf[1][n] = inv[n - 1];
    for (int len = n - 1; len; len--){
        for (int l = 1; l + len - 1 <= n; l++){
            const int r = l + len - 1;
            while (p[l] >= r + 1 && sum[l][r] <= sum[r + 1][p[l]]){
                p[l]--;
            }
            f[l][r] = mod_add(suf[l][r + 1], mod - suf[l][p[l] + 1]);
            while (q[r] <= l - 1 && sum[l][r] < sum[q[r]][l - 1]){
                q[r]++;
            }
            f[l][r] = mod_add(f[l][r], mod_add(pre[l - 1][r], mod - pre[q[r] - 1][r]));
            pre[l][r] = mod_add(pre[l - 1][r], (long long)f[l][r] * inv[r - l] % mod);
            suf[l][r] = mod_add(suf[l][r + 1], (long long)f[l][r] * inv[r - l] % mod);
        }
    }
    for (int i = 1; i <= n; i++){
        printf("%d\n", f[i][i]);
    }

return 0;
}
```
