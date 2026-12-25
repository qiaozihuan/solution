不知为啥我就是喜欢数学题……

## 算法背景

Chirp Z-Transform（CZT），又称 Bluestein 算法，用于高效计算多项式在任意等比数列点上的值。  
通常的 DFT 计算的是单位根处的值，效率也是不必理会。而 CZT 可以处理任意等比采样点 $c^0, c^1, \dots, c^{m-1}$，非常的高级。

核心是一个组合恒等式：

$$
ik = \binom{i+k}{2} - \binom{i}{2} - \binom{k}{2}
$$

其中 $\binom{x}{2} = \dfrac{x(x-1)}{2}$。  
利用这个恒等式，直接将 $c^{ik}$ 拆成三部分，从而把多点求值转化为卷积，再利用 NTT 加速。

## 算法介绍

题目要求计算：

$$
P(c^k) = \sum_{i=0}^{n-1} a_i c^{ik}, \quad k=0,1,\dots,m-1
$$

由恒等式：

$$
ik = \binom{i+k}{2} - \binom{i}{2} - \binom{k}{2}
$$

可得：

$$
c^{ik} = c^{-\binom{k}{2}} \cdot c^{-\binom{i}{2}} \cdot c^{\binom{i+k}{2}}
$$

So：

$$
P(c^k) = c^{-\binom{k}{2}} \sum_{i=0}^{n-1}
\left( a_i c^{-\binom{i}{2}} \right)
c^{\binom{i+k}{2}}
$$

令

$$
b_i = a_i \cdot c^{-\binom{i}{2}}, \qquad g_j = c^{\binom{j}{2}}
$$

则内层求和为：

$$
S_k = \sum_{i=0}^{n-1} b_i g_{i+k}
$$

这个柿子，If 你直接算就会【不可抗力】，所以为了 NTT，为了使用卷积，将 $b_i$ 反转：

$$
r_j = b_{n-1-j}
$$

Than：

$$
(r * g)_{n-1+k}
= \sum_{j=0}^{n-1} r_j g_{n-1+k-j}
= \sum_{i=0}^{n-1} b_i g_{i+k}
= S_k
$$

所以只需要：

1. 预处理 $c^{-\binom{t}{2}}$；
2. 构造反转序列 $r$；
3. 构造核序列 $g$；
4. 用 NTT 计算卷积；
5. 对每个 $k$，取卷积结果位置 $n-1+k$ 并乘上 $c^{-\binom{k}{2}}$。
## 正确性证明

### 1. 恒等式证明

$$
\begin{aligned}
\binom{i+k}{2} - \binom{i}{2} - \binom{k}{2}
&= \frac{(i+k)(i+k-1) - i(i-1) - k(k-1)}{2} \\
&= \frac{i^2+2ik+k^2-i-k - i^2+i - k^2+k}{2} \\
&= \frac{2ik}{2} = ik
\end{aligned}
$$

因此：

$$
c^{ik} = c^{-\binom{k}{2}} \cdot c^{-\binom{i}{2}} \cdot c^{\binom{i+k}{2}}
$$

### 2. 卷积对应关系

定义：

$$
b_i = a_i c^{-\binom{i}{2}}, \quad g_t = c^{\binom{t}{2}}, \quad r_j = b_{n-1-j}
$$

卷积：

$$
(r*g)_p = \sum_{j=0}^{n-1} r_j g_{p-j}
$$

取 $p = n-1+k$：

$$
(r*g)_{n-1+k}
= \sum_{j=0}^{n-1} b_{n-1-j} \cdot g_{n-1+k-j}
$$

令 $i = n-1-j$，则 $j = n-1-i$，且：

$$
n-1+k-j = n-1+k-(n-1-i) = i+k
$$

所以：

$$
(r*g)_{n-1+k} = \sum_{i=0}^{n-1} b_i g_{i+k} = S_k
$$

最终：

$$
P(c^k) = c^{-\binom{k}{2}} S_k
= (r*g)_{n-1+k} \cdot c^{-\binom{k}{2}}
$$

### 3. 特殊情形 $c=0$

当 $c=0$ 时，$c^{-1}$ 不存在，不能使用上述推导，需要特判。

此时：

- $k=0$ 时，$c^0 = 1$，所以 $P(c^0) = P(1) = \sum_{i=0}^{n-1} a_i$；
- $k \ge 1$ 时，$0^k = 0$，所以 $P(0) = a_0$。

因此输出 $P(1), a_0, a_0, \dots, a_0$。
## 复杂度证明

- 预处理 `neg_binom` 与 `arr2`：$O(n+m)$；
- 构造 `arr1`：$O(n)$；
- 卷积长度：
  $$
  L = n + m - 1
  $$
  $$
  \text{conv\_len} = n + L - 1 = 2n + m - 2
  $$
  NTT 长度 $N$ 为不小于 $2n+m-2$ 的 2 的幂，故 $N < 2(2n+m-2) = O(n+m)$；
- 三次 NTT 复杂度：$O(N \log N) = O((n+m)\log(n+m))$。

总时间复杂度：$O((n+m)\log(n+m))$。  
空间复杂度：$O(n+m)$。
## 标准代码实现

```cpp
#include <bits/stdc++.h>
using namespace std;
const int MOD = 998244353;
const int G = 3;
long long modpow(long long a, long long e) {
    long long res = 1;
    while (e) {
        if (e & 1) res = res * a % MOD;
        a = a * a % MOD;
        e >>= 1;
    }
    return res;
}
void ntt(vector<int>& a, bool invert) {
    int n = a.size();
    for (int i = 1, j = 0; i < n; i++) {
        int bit = n >> 1;
        for (; j & bit; bit >>= 1) j ^= bit;
        j ^= bit;
        if (i < j) swap(a[i], a[j]);
    }
    for (int len = 2; len <= n; len <<= 1) {
        int wlen = (int)modpow(G, (MOD - 1) / len);
        if (invert) wlen = (int)modpow(wlen, MOD - 2);
        for (int i = 0; i < n; i += len) {
            long long w = 1;
            for (int j = 0; j < len / 2; j++) {
                int u = a[i + j];
                int v = (int)(a[i + j + len / 2] * w % MOD);
                a[i + j] = u + v < MOD ? u + v : u + v - MOD;
                a[i + j + len / 2] = u - v >= 0 ? u - v : u - v + MOD;
                w = w * wlen % MOD;
            }
        }
    }
    if (invert) {
        int inv_n = (int)modpow(n, MOD - 2);
        for (int& x : a) x = (long long)x * inv_n % MOD;
    }
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n, c, m;
    cin >> n >> c >> m;
    if (c == 0) {
        long long sum = 0;
        int a0 = 0;
        for (int i = 0; i < n; ++i) {
            int ai;
            cin >> ai;
            sum = (sum + ai) % MOD;
            if (i == 0) a0 = ai;
        }
        cout << sum;
        for (int k = 1; k < m; ++k) cout << ' ' << a0;
        cout << '\n';
        return 0;
    }
    int cinv = (int)modpow(c, MOD - 2);
    int leg = max(n, m);
    vector<int> ben(leg);
    ben[0] = 1;
    long long flipcur = 1;
    for (int t = 1; t < leg; ++t) {
        ben[t] = (long long)ben[t - 1] * flipcur % MOD;
        flipcur = flipcur * cinv % MOD;
    }
    int L = n + m - 1;
    int clen = n + L - 1;
    int N = 1;
    while (N < clen) N <<= 1;
    vector<int> arr1(N, 0), arr2(N, 0);
    for (int i = 0; i < n; ++i) {
        int ai;
        cin >> ai;
        arr1[n - 1 - i] = (long long)ai * ben[i] % MOD;
    }
    arr2[0] = 1;
    long long cur = 1;
    for (int j = 1; j < L; ++j) {
        arr2[j] = (long long)arr2[j - 1] * cur % MOD;
        cur = cur * c % MOD;
    }
    ntt(arr1, false);
    ntt(arr2, false);
    for (int i = 0; i < N; ++i) arr1[i] = (long long)arr1[i] * arr2[i] % MOD;
    ntt(arr1, true);
    for (int k = 0; k < m; ++k) {
        int ans = (long long)arr1[n - 1 + k] * ben[k] % MOD;
        if (k > 0) cout << ' ';
        cout << ans;
    }
    cout << '\n';
    return 0;
}
```
