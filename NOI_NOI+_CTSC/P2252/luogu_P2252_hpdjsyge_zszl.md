# 题解：P2252 [SHOI2002] 取石子游戏 |【模板】威佐夫博弈

## 前言

下文的【注意事项】和【代码】均采用 C++14 (GCC 9) 的标准。

借用部分 [liangyl 的题解](https://www.luogu.com.cn/article/il6x5ayl)。

[洛谷题目](https://www.luogu.com.cn/problem/P2252)

## 结论

先给出结论：

令 $\phi = \dfrac {1 + \sqrt 5} 2$，则，对于形式 $(a, b)$，令 $k = b - a, t = [k\phi]$，先手输当且仅当 $a = t$。其中 $[x]$ 表示不超过 $x$ 的最大整数。

但是，由于计算 $\phi$ 可能会导致精度丢失，所以，需要转换为整数的形式：

$$\begin{equation}
(2a - k)^2 \le 5k^2 \le (2a + 2 - k) ^ 2
\end{equation}$$

## 解法

先证明 $a = t \Leftrightarrow (1)$

由 $a = t, t \in \mathbb Z, t = [k\phi]$，得：

$$a \le k\phi < a + 1$$

带入 $\phi$，同时乘 2：

$$2a \le k(1 + \sqrt 5) < 2a + 2$$

移项：

$$2a - k \le \sqrt 5 k < 2a + 2 - k$$

平方，即得 $(1)$。

下面证明 $(1)$。

首先，引用 _[Beatty 定理](https://baike.baidu.com/item/%E8%B4%9D%E4%BA%9A%E8%92%82%E5%AE%9A%E7%90%86/12284007)_：设 $\alpha, \beta$ 是无理数，且 $\dfrac 1 \alpha + \dfrac 1 \beta = 1$，设 $A = \{n\alpha \mid n \in \mathbb N ^ +\}, B = \{n\beta \mid n \in \mathbb N ^ +\}$，则 $A \cup B = \mathbb N ^ +$，且 $A \cap B = \varnothing$，也就是说，$A, B$ 完成了对正整数集的划分。

取 $\alpha = \phi, \beta = \phi + 1$。显然：$\dfrac 1 \phi + \dfrac 1 {\phi + 1} = 1$。故先手失败可表示为二元组 $(a_k, b_k) = ([k\phi], [k\phi + k]) = ([k\phi], [k\phi] + k)$。保留 $k = b - a$。

先证必要性：

若 $(a, b)$ 使得先手失败，则存在 $n \in \mathbb N ^ +$，使得

$$\begin{aligned} a &= [n\phi], \\ b &= a + n \end{aligned}$$

此时 $k = b - a = n$，故 $a = [k\phi]$

再证充分性：

若 $a = [k\phi]$，则：

$$k\phi - 1 < [k\phi] = a \le k]\phi$$

带入 $b = a + k$，得：

$$b \le k(\phi + 1)$$

于是：

$$b > (k\phi + 1) - 1$$

则 $b = [k(\phi + 1)] = [k \phi + k]$

再由 $a = t \Leftrightarrow (1)$，得，结论成立。

## 代码

### 无注释版

```c++
#include <bits/stdc++.h>
using namespace std;
long long a, b;
int main() {
    cin >> a >> b;
    if (a == 0 && b == 0) {
        cout << '0';
        return 0;
    }
    if (a > b) swap(a, b);  
    const long long k = b - a;
    const long long LHS = (2 * a - k) * (2 * a - k);
    const long long mid = 5 * k * k;
    const long long RHS = (2 * (a + 1) - k) * (2 * (a + 1) - k);
    if (LHS <= mid && mid < RHS) cout << '0';
    else cout << '1';
    return 0;
}
```

### 有注释版

```c++
#include <bits/stdc++.h>
using namespace std;
long long a, b;
int main() {
    cin >> a >> b;
    if (a == 0 && b == 0) { // (0, 0) 特判
        cout << '0';
        return 0;
    }
    if (a > b) swap(a, b); // 保证 k >= 0
    const long long k = b - a; // 计算 k
    const long long LHS = (2 * a - k) * (2 * a - k); // 左边
    const long long mid = 5 * k * k; // 中间
    const long long RHS = (2 * (a + 1) - k) * (2 * (a + 1) - k); // 右边
    if (LHS <= mid && mid < RHS) cout << '0'; // 先手输
    else cout << '1'; // 先手赢
    return 0;
}
```
