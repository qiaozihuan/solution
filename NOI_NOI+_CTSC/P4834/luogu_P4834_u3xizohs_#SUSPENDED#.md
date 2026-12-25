# [P4834 萨塔尼亚的期末考试](https://www.luogu.com.cn/problem/P4834) 题解

### 题目概括（思路）：

- 有 $n$ 个点电荷，第 $i$ 个电荷给试探电荷的吸引力与 $i$ 成正比，因此被吸到第 $i$ 个电荷的概率为 $\Pr(i)=\frac{i}{\sum_{j=1}^n j}=\frac{i}{\tfrac{n(n+1)}{2}}$。

- 每个点电荷触碰后释放能量为 $\mathrm{Fib}(i)$（$\mathrm{Fib}$ 为斐波那契数列数列，也叫兔子数列，如果不会，请先通过[本题目](https://www.luogu.com.cn/problem/P1962)）。

::::warning[注意]
* $\mathrm{Fib}(1)=\mathrm{Fib}(2)=1$。
::::

- 要求期望能量 $E=\sum_{i=1}^n \Pr(i)\cdot\mathrm{Fib}(i)=\frac{1}{\tfrac{n(n+1)}{2}}\sum_{i=1}^ni\cdot\mathrm{Fib}(i)$。
  
- 令 $S(n)=\sum_{i=1}^n i\cdot\mathrm{Fib}(i)$。证明可得闭式：$S(n)=n\cdot\mathrm{Fib}(n+2)-\mathrm{Fib}(n+3)+2$。因此答案为：$E\equiv 2\cdot S(n)\cdot (n)^{-1}\cdot (n+1)^{-1}\bmod MOD$。

::::warning[注意]
* 一定一定一定要 **取模** 不然你就是 [$10$ 分](https://www.luogu.com.cn/record/257438118)。
::::

### 具体实现

- 计算斐波那契：用 $2 \times 2$ 矩阵快速幂。

- 注意处理 $k$（$k = 1$,$2$）的特例。

- **实现上注意所有乘加都取模并加上 `MOD` 做非负化**。

---

### 推导

令 $F_k=\mathrm{Fib}(k)$，且 $F_1=F_2=1$，$F_{k+2}=F_{k+1}+F_k$。

> 从 $F_k=F_{k+2}-F_{k+1}$ 出发：

- $S(n)=\sum_{i=1}^n iF_i = \sum_{i=1}^n i(F_{i+2}-F_{i+1}) =\sum_{i=1}^n iF_{i+2} - \sum_{i=1}^n iF_{i+1}$。

> 令 $k=i+2$ 或 $k=i+1$：

- $\sum_{i=1}^n iF_{i+2}=\sum_{k=3}^{n+2} (k-2)F_k$，$\qquad\sum_{i=1}^n iF_{i+1}=\sum_{k=2}^{n+1} (k-1)F_k$。

> 因此

$S(n)=\sum_{k=3}^{n+2} (k-2)F_k - \sum_{k=2}^{n+1} (k-1)F_k$。

> 把两和拆开合并公共下标 $k = 3$ 到 $n + 1$，并处理端点：

$S(n)=\sum_{k=3}^{n+1}[(k-2)-(k-1)]F_k + nF_{n+2} - F_2 = -\sum_{k=3}^{n+1} F_k + nF_{n+2} -1$。

> 利用 $\sum_{k=1}^{n+1}F_k=F_{n+3}-1$，得到

$\sum_{k=3}^{n+1}F_k=(F_{n+3}-1)-F_1-F_2=F_{n+3}-3$。

> 代回得：

$S(n) = - (F_{n+3}-3) + nF_{n+2} -1 = nF_{n+2} - F_{n+3} +2$。

### [AC](https://www.luogu.com.cn/record/257438395) 代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int MOD = 998244353;
struct Matrix {
    long long a[2][2];
    Matrix() {
        memset(a, 0, sizeof(a));
    }
    Matrix operator * (const Matrix& other) const {
        Matrix ans;
        for (int i = 0; i < 2; ++i) {
            for (int j = 0; j < 2; ++j) {
                for (int k = 0; k < 2; ++k) {
                    ans.a[i][j] = (ans.a[i][j] + a[i][k] * other.a[k][j]) % MOD;
                }
            }
        }
        return ans;
    }
};
Matrix mpow(Matrix a, long long x) {
    Matrix ans;
    ans.a[0][0] = 1;
    ans.a[1][1] = 1;
    while (x > 0) {
        if (x & 1) {
            ans = ans * a;
        }
        a = a * a;
        x >>= 1;
    }
    return ans;
}
long long ksm(long long base, long long x) {
    long long ans = 1;
    base %= MOD;
    while (x > 0) {
        if (x & 1) {
            ans = (ans * base) % MOD;
        }
        base = (base * base) % MOD;
        x >>= 1;
    }
    return ans;
}
long long fbnq(long long k) {
    if (k == 0) {
        return 0;
    }
    if (k == 1 || k == 2) {
        return 1;
    }
    Matrix a;
    a.a[0][0] = 1;
    a.a[0][1] = 1;
    a.a[1][0] = 1;
    a.a[1][1] = 0;
    Matrix ans = mpow(a, k - 2);
    return (ans.a[0][0] + ans.a[0][1]) % MOD;
}
int main() {
    int T;
    cin >> T;
    while (T--) {
        long long n;
        cin >> n;
        long long f1 = fbnq(n + 2);
        long long f2 = fbnq(n + 3);
        long long sum = ((n % MOD) * f1) % MOD;
        sum = (sum - f2 + MOD) % MOD; 
        sum = (sum + 2) % MOD;
        long long invn = ksm(n % MOD, MOD - 2);
        long long invn1 = ksm((n + 1) % MOD, MOD - 2);
        long long ans = (2 * sum) % MOD;
        ans = (ans * invn) % MOD;
        ans = (ans * invn1) % MOD;
        cout << ans << '\n';
    }
    return 0;
}
```
