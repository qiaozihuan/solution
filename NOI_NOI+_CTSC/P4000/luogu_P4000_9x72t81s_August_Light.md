# P4000 斐波那契数列 题解

矩阵 BSGS。

[题目传送门](https://www.luogu.com.cn/problem/P4000)

**请注意数据范围**。

确保你要找的不是：
- [B2064 斐波那契数列](https://www.luogu.com.cn/problem/B2064)（递推）
- [P1962 斐波那契数列](https://www.luogu.com.cn/problem/P1962)（矩阵快速幂）

## 题意简述

求 $\text{fib}_n \bmod p$。

$n \le 10^{3 \times 10^7}, p < 2^{31}$。

## 前置知识

$\pi(p)$ 为斐波那契数列在模 $p$ 意义下最小循环节长度。

最重要的前置知识：$\pi(p) \le 6p$。
- [P4994 终于结束的起点](https://www.luogu.com.cn/problem/P4994)

## 解法

[不是首创](https://rusun.blog.luogu.org/solution-p4000)。

定义两个向量 / 方阵在模 $p$ 意义下同余，当且仅当对应位置上的数在模 $p$ 意义下同余。

不难发现：

$$\begin{bmatrix} \text{fib}_{i+1} \\ \text{fib}_{i} \end{bmatrix} \equiv \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}^{i-j} \begin{bmatrix} \text{fib}_{j+1} \\ \text{fib}_{j} \end{bmatrix} \pmod p$$

若 $i \ne j$，当 $\begin{bmatrix} \text{fib}_{i+1} \\ \text{fib}_{i} \end{bmatrix} \equiv \begin{bmatrix} \text{fib}_{j+1} \\ \text{fib}_{j} \end{bmatrix} \pmod p$ 时（即循环节出现，为 $i-j$），且 $i-j$ 最小时，有：

$$\begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}^{\pi(p)} \equiv \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \pmod p$$

可用 BSGS 算法求解 $\pi(p)$。

### BSGS

BSGS 算法（大步小步算法）常用于求解这样的方程：

$$A^x \equiv B \pmod p$$

```cpp
ll BSGS(ll a, ll b) {
    umap<ll, ll> mp;
    ll t = sqrt(MOD) + 1;
    ll cur = 1;
    for (ll i = 1; i <= t; i++) {
        (cur *= a) %= MOD;
        mp[b * cur % MOD] = i;
    }
    // cur == pow(a, t)
    ll cur2 = cur;
    for (ll i = 1; i <= t; i++) {
        if (mp.find(cur2) != mp.end())
            return i * t - mp[cur2];
        (cur2 *= cur) %= MOD;
    }
    return -1; // No Solution
}
```

求出的 $x$ 保证是模意义下最小的解。

~~这个算法过于简单，我感觉看代码比讲解更容易理解，所以不讲解了。~~

此题就是把 $A,B$ 从模意义下的数变为了矩阵，求解是一样的原理。

需要注意：$\pi(p)=0$ 确实是这个方程的解，但是不是我们想要的。需要改一点点，具体看代码。

## 总结

- 主流做法：矩阵光速幂 & 生日悖论
  - 缺点：时间复杂度：$O(\sqrt n)$。瓶颈：光速幂预处理、生日悖论期望复杂度
  - 缺点：难以想到
  - 缺点：求出的不是最短循环节
  - （个人因素）缺点：[我写挂了](https://www.luogu.com.cn/discuss/755936)
- 数论做法：二次剩余
  - 优点：时间复杂度：$O(\sqrt n)$（可用 PR 优化）。瓶颈：分解质因数
  - 缺点：推导难度大
  - 缺点：求出的不是最短循环节
- [神仙](https://rusun.blog.luogu.org/solution-p4000)做法：矩阵 BSGS
  - 缺点：时间复杂度：$O(\sqrt n)$。瓶颈：BSGS
  - 优点：非常容易想到
  - 优点：代码简单
  - 优点：求出的是最短循环节

## 代码

码风非常好！

注：哈希表用了 `unordered_map`，可能会被卡。

坑点：题目全文没说 $n$ 可以等于 $0$，但是确实有 $n=0$ 的数据存在。

```cpp
#include <bits/stdc++.h>
#define umap unordered_map
using namespace std;
typedef long long ll;
typedef unsigned long long ull;

string S;
ll MOD;

const int L = 2;
const ull BASE = 13331;
struct Matrix {
    ll M[L+1][L+1];
    ll *operator[](int p) {
        return M[p];
    }
    void clear() {
        memset(M, 0, sizeof M);
    }
    void reset() {
        clear();
        for (int i = 1; i <= L; i++)
            M[i][i] = 1;
    }
    Matrix friend operator*(Matrix A, Matrix B) {
        Matrix C; C.clear();
        for (int i = 1; i <= L; i++)
            for (int k = 1; k <= L; k++)
                for (int j = 1; j <= L; j++)
                    (C[i][j] += A[i][k] * B[k][j] % MOD) %= MOD;
        return C;
    }
    ull hs() { // hash
        ull ret = 0;
        for (int i = 1; i <= L; i++)
            for (int j = 1; j <= L; j++)
                ret = ret * BASE + M[i][j];
        return ret;
    }

};
Matrix qpow(Matrix A, ll b) {
    Matrix Ret; Ret.reset();
    while (b) {
        if (b & 1)
            Ret = Ret * A;
        A = A * A;
        b >>= 1;
    }
    return Ret;
}

ll BSGS(Matrix A, Matrix B) {
    umap<ull, ll> mp;
    ll t = sqrt(MOD * 6) + 1;
    Matrix Cur; Cur.reset();
    for (ll i = 1; i <= t; i++) {
        mp[(Cur * B).hs()] = i-1;
        Cur = A * Cur;
    }
    Matrix Cur2 = Cur;
    for (ll i = 1; i <= t; i++) {
        if (mp.find(Cur2.hs()) != mp.end())
            return i * t - mp[Cur2.hs()];
        Cur2 = Cur * Cur2;
    }
    return -1;
}

Matrix A, I;
void init() {
    A[1][1] = 1; A[1][2] = 1;
    A[2][1] = 1; A[2][2] = 0;

    I[1][1] = 1; I[1][2] = 0;
    I[2][1] = 0; I[2][2] = 1;
}

ll fib(ll n) {
    if (n == 0)
        return 0;
    return qpow(A, n-1)[1][1];
}

int main() { ios::sync_with_stdio(0); cin.tie(0);
    cin >> S >> MOD;
    if (MOD == 1) {
        cout << 0 << endl;
        return 0;
    }
    init();
    ll pi = BSGS(A, I);
    ll n = 0;
    for (auto c : S)
        n = (n * 10 + (c - '0')) % pi;
    cout << fib(n) << endl;
    return 0;
}
```
