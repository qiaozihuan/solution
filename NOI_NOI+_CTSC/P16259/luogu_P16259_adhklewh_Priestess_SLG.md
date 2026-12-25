场切了，来写一篇题解。

## Description

给定整数 $n$，计算

$$
\sum\limits_{a,b\text{ are permutation of }1\sim n}\sum\limits_{i=1}^{n-1}[[\max\limits_{j=1}^ia_j\ge\max\limits_{j=1}^ib_j]\neq[\max\limits_{j=1}^{i+1}a_j\ge\max\limits_{j=1}^{i+1}b_j]]
$$

对大质数 $998244353$ 取模后的结果。

## Solution

这里记 $x_i=\max\limits_{j=1}^ia_j,y_i=\max\limits_{j=1}^ib_j$。

考虑先套路的拆贡献，对每个位置 $i$（$1\le i<n$），统计有多少对 $1\sim n$ 的排列 $(a,b)$ 在 $i$ 位置满足艾弗森括号内的条件，对答案产生 $1$ 的贡献。

考虑什么时候可能产生贡献。容易发现，如果 $a_{i+1}$ 和 $b_{i+1}$ 同时不是其所在排列的前缀最大值，那么显然不会改变对应前缀最大值的大小关系，条件一定不会成立。因此需要考虑下面的三种情况：

### 1. $a_{i+1}$ 是 $a$ 的前缀最大值，但 $b_{i+1}$ 不是 $b$ 的前缀最大值

此时当且仅当 $x_i<y_{i+1}\le x_{i+1}$ 时括号内条件成立。

考虑枚举 $b_1,b_2,\ldots,b_{i+1}$ 的最大值为 $k$，则此时因为钦定 $b_{i+1}$ 不是序列的前缀最大值，因此最大值只能在 $b_1\sim b_i$ 中产生，共有 $i$ 种选法。对于 $b$ 这个前缀的剩下 $i$ 个位置，其值只能在 $1\sim k-1$ 里不重复的选取，方案数为 $\binom{k-1}ii!$。

此时因为又有 $x_i<y_{i+1}=y_i=k$，因此 $a_1\sim a_i$ 的值一定比 $y_i=k$ 要小，因此 $a_1\sim a_i$ 中的元素的值也只能在 $1\sim k-1$ 里不重复的选取，方案数也为 $\binom{k-1}ii!$。

然后考虑确定前缀最大值 $a_{i+1}$ 的值。因为此时没有其余限制条件了，$a_{i+1}$ 可以在 $k\sim n$ 中随意选取，方案数为 $n-k+1$。

最后剩下 $a,b$ 两个序列 $i+2\sim n$ 位没有填写，显然此时这些位置没有其余限制条件，方案数均为 $(n-i-1)!$。

把上面所有计数的部分合起来，就可以得到固定要算贡献的位置 $i$ 时，该部分的答案为：

$$
F_1(i)=(i!)^2((n-i-1)!)^2i\sum\limits_{k=i+1}^n(n-k+1)\binom{k-1}{i}^2
$$

可以 $O(n^2)$ 时间复杂度计算答案。

### 2. $a_{i+1}$ 不是 $a$ 的前缀最大值，但 $b_{i+1}$ 是 $b$ 的前缀最大值

此时当且仅当 $y_i\le x_{i+1}<y_{i+1}$ 时括号内条件成立。同样考虑类比上面的方法计数：

考虑枚举 $a_1,a_2,\ldots,a_{i+1}$ 的最大值为 $k$，则此时因为钦定 $a_{i+1}$ 不是序列的最大值，因此最大值只能在 $a_1\sim a_i$ 中产生，共有 $i$ 种选法。对于 $a$ 这个前缀的剩下 $i$ 个位置，其值只能在 $1\sim k-1$ 里不重复的选取，方案数为 $\binom{k-1}ii!$。

此时因为又有 $y_i\le x_{i+1}=x_i=k$，因此 $a_1\sim a_i$ 的值一定不会超过 $x_i=k$，因此 $a_1\sim a_i$ 中的元素的值也只能在 $1\sim k$ 里不重复的选取，方案数也为 $\binom{k}ii!$。

然后考虑确定前缀最大值 $b_{i+1}$ 的值。因为此时没有其余限制条件了，$b_{i+1}$ 可以在 $k+1\sim n$ 中随意选取，方案数为 $n-k$。

最后剩下 $a,b$ 两个序列 $i+2\sim n$ 位没有填写，显然此时这些位置没有其余限制条件，方案数均为 $(n-i-1)!$。

把上面所有计数的部分合起来，就可以得到固定要算贡献的位置 $i$ 时，该部分的答案为：

$$
F_2(i)=(i!)^2((n-i-1)!)^2i\sum\limits_{k=i+1}^{n-1}(n-k)\binom{k-1}{i}\binom ki
$$

同样可以 $O(n^2)$ 时间复杂度计算答案。

### 3. $a_{i+1}$ 是 $a$ 的前缀最大值，且 $b_{i+1}$ 也是 $b$ 的前缀最大值

考虑继续分类讨论计数答案：

#### 3.1 $x_{i+1}<y_{i+1}$

此时当且仅当 $x_i\ge y_i$ 时括号内条件成立。此时 $a,b$ 两个序列的最大值的位置已经确定，枚举最大值的值不会对计数答案有太大的帮助，因此考虑改枚举次大值：枚举 $a_1,a_2,\ldots,a_{\red i}$ 的最大值为 $k$，则此时最大值可以在前 $i$ 个位置里随意选择，共有 $i$ 种选法。而对于 $a$ 这个前缀的剩下 $i-1$ 个位置，其值只能在 $1\sim k-1$ 中不重复的选取，方案数为 $\binom{k-1}{i-1}(i-1)!$。

而对于 $b_1,b_2,\ldots,b_i$ 这个前缀的计数是比较容易的，因为这个前缀里最大值不能超过 $k$，因此总方案数就是 $\binom kii!$。

然后还需要计数 $a_{i+1},b_{i+1}$ 两个值的选择方案。此时两个数的值都必须严格大于 $k$，且必须满足 $a_{i+1}<b_{i+1}$，因此选择的方案数就是 $\binom{n-k}2$。

最后剩下 $a,b$ 两个序列的 $i+2\sim n$ 位没有填写，显然此时这些位置没有其余限制条件，方案数均为 $(n-i-1)!$。

把上面所有计数的部分合起来，就可以得到固定要算贡献的位置 $i$ 时，该部分的答案为：

$$
F_3(i)=(i!)^2((n-i-1)!)^2\sum\limits_{k=i}^{n-1}\binom{k-1}{i-1}\binom ki\binom{n-k}2
$$

同样可以 $O(n^2)$ 时间复杂度计算答案。

#### 3.2 $x_{i+1}\ge y_{i+1}$

此时当且仅当 $x_i<y_i$ 时括号内条件成立。同样考虑枚举 $b_1,b_2,\ldots,b_{\red i}$ 的最大值为 $k$，则此时最大值可以在 $i$ 个位置里随意选择，共有 $i$ 种选法。而对于 $b$ 这个前缀的剩下 $i-1$ 个位置，其值只能在 $1\sim k-1$ 中不重复的选取，方案数为 $\binom{k-1}{i-1}(i-1)!$。

而对于 $a_1,a_2,\ldots,a_i$ 这个前缀的计数是比较容易的，因为这个前缀里最大值不能超过 $k-1$，因此总方案数就是 $\binom{k-1}ii!$。

然后还需要计数 $a_{i+1},b_{i+1}$ 两个值的选择方案。此时两个数的值都必须严格大于 $k$，且必须满足 $a_{i+1}\ge b_{i+1}$，因此选择的方案数就是 $\binom{n-k+1}2$。

把上面所有计数的部分合起来，就可以得到固定要算贡献的位置 $i$ 时，该部分的答案为：

$$
F_4(i)=(i!)^2((n-i-1)!)^2\sum\limits_{k=i}^{n-1}\binom{k-1}{i-1}\binom{k-1}i\binom{n-k+1}2
$$

同样可以 $O(n^2)$ 时间复杂度计算答案。

### Optimize it!

直接按照上面给出的做法计算答案，时间复杂度为 $O(n^2)$ 无法在题目给出的约束条件中通过。但是看上去 $F_{1,2,3,4}(i)$ 都很能卷积……？

#### 卷积处理 $F_1(i)$

$$
\begin{aligned}
F_1(i)&=(i!)^2((n-i-1)!)^2i\sum\limits_{k=i+1}^n(n-k+1)\binom{k-1}{i}^2\\
&=(i!)^2((n-i-1)!)^2\sum\limits_{k=0}^{n-i-1}(k+1)((n-k-1)!)^2\frac{1}{((n-i-1-k)!)^2}\\
\end{aligned}
$$

记 $A_k=(k+1)((n-k-1)!)^2,B_k=\frac1{k^2}$，则令 $C=A\odot B$ 即 $C$ 是 $A,B$ 两数组的等和卷积，有 $F_1(i)=C_{n-i-1}$，一次 NTT 卷积即可 $O(n\log n)$ 时间复杂度内求解问题。

#### 卷积处理 $F_2(i),F_3(i),F_4(i)$

和卷积处理 $F_1(i)$ 的过程基本一样，~~这里偷个懒不写了。~~

因此本题可以在 $O(n\log n)$ 时间复杂度内解决。

```cpp line-numbers
int fac[N], inv[N], ifac[N];
inline int binom(int a, int b) {
    if (b < 0 || a < b) return 0;
    return fac[a] * ifac[b] % mod * ifac[a - b] % mod;
}
signed main() {
    cin.tie(0)->sync_with_stdio(false);
    int n; cin >> n;
    fac[0] = inv[0] = ifac[0] = fac[1] = inv[1] = ifac[1] = 1;
    for (int i = 2; i < N; ++i) {
        fac[i] = fac[i - 1] * i % mod;
        inv[i] = mod - inv[mod % i] * (mod / i) % mod;
        ifac[i] = ifac[i - 1] * inv[i] % mod;
    }
    vector<int> a(n), b(n);
    for (int i = 0; i < n; ++i) a[i] = (i + 1) * fac[n - i - 1] % mod * fac[n - i - 1] % mod;
    for (int i = 0; i < n; ++i) b[i] = ifac[i] * ifac[i] % mod;
    vector<int> c = PolyFast::convolution(a, b);
    cerr << "#1\n";
    a.clear(), b.clear(), a.resize(n), b.resize(n);
    for (int i = 0; i < n; ++i) a[i] = (i + 1) * fac[n - i - 2] % mod * fac[n - i - 1] % mod;
    for (int i = 1; i < n; ++i) b[i] = ifac[i - 1] * ifac[i] % mod;
    vector<int> d = PolyFast::convolution(a, b);
    cerr << "#2\n";
    a.clear(), b.clear(), a.resize(n), b.resize(n);
    for (int i = 0; i < n; ++i) a[i] = i * (i + 1) / 2 % mod * fac[n - i - 2] % mod * fac[n - i - 1] % mod;
    for (int i = 0; i < n; ++i) b[i] = ifac[i] * ifac[i] % mod;
    vector<int> e = PolyFast::convolution(a, b);
    cerr << "#3\n";
    a.clear(), b.clear(), a.resize(n), b.resize(n);
    for (int i = 0; i < n; ++i) a[i] = i * (i + 1) / 2 % mod * fac[n - i - 1] % mod * fac[n - i - 1] % mod;
    for (int i = 0; i < n; ++i) b[i] = ifac[i] * ifac[i + 1] % mod;
    vector<int> f = PolyFast::convolution(a, b);
    cerr << "#4\n";
    int res = 0;
    assert(e.size() >= n && f.size() >= n && c.size() >= n && d.size() >= n);
    for (int i = 0; i < n - 1; ++i) res = (res + (n - i - 1) * fac[i] % mod * fac[i] % mod * (c[i] + d[i] + e[i] + f[i]) % mod) % mod;
    cout << res << '\n';
    return 0;
}
```
