**题目 1** (C. 转轴). 给定 $n$ 个实数
$r_0, \dots, r_{n - 1} \in [0, 1)$. 定义这组实数的 $F$-值为
$$F(r) = \sum_{0 \le i < j < n} \min\left(|r_i - r_j|, 1 - |r_i - r_j|\right).$$
每次操作可以选择一个 $r_i$, 使其变为任意一个 $\lambda \in [0, 1)$. 请在
$\left\lfloor\dfrac n2\right\rfloor$ 次操作, 使得 $F$-值最大, 且过程中,
$F$-值单调不降.


**定理 1**. $F$-值最大值当存在 $\left\lfloor \dfrac n2 \right\rfloor$
对 $\{r_i, r_j\}$ 使得 $|r_i - r_j| = \dfrac 12$ 时取得.

*Proof.* 记 $d(x, y) = \min(|x - y|, 1 - |x - y|)$. 一个点 $v$
的贡献显然是它到其它点的 $d$-值之和. 考虑某个点 $p$ 的
$$A(p) = \sum_{0 \le i < n} d(r_i, p)$$ 的最大值, 这是一个分段线性函数,
每遇到一个 $r_i$, 斜率 $+2$, 每遇到一个 $r_i + \dfrac 12$, 斜率 $-2$.
因此斜率第一次变号处在于某一个 $r_i + \dfrac 12$. 逐一加点即证定理. ◻

**定理 2**. 令 $r_0 < r_1 < \dots < r_{n - 1}$, 令
$r_{\lfloor n / 2 \rfloor + i} \gets r_i + \dfrac 12$ ($\bmod 1$ 意义下)
是正确的.

*Proof.* 只需证明它单调不降. 注意到, 如果已经完成了
$r_{\lfloor n / 2 \rfloor} \gets r_0 + \dfrac 12$, 那么 $0$ 与
$\left\lfloor \dfrac n2 \right\rfloor$ 的总贡献和为固定的.
因此我们可以删去 $r_0$ 与 $r_{\lfloor n / 2 \rfloor}$.
同理我们可以删去其它已配对元素. 所以不妨假设我们尚未执行任何一个操作,
这样只需注意到 $\lambda \to \mu$ 时, 考虑
$C = \dfrac{\lambda + \mu}{2}$, 则 $C$ 和 $C + \dfrac 12$ 将
$\mathbb R/\mathbb Z$ 分成两半, 其中含有 $\lambda$ 的那半有的贡献差为正,
含有 $\mu$ 的那半有的贡献差为负. 如果选定坐标系让 $C = 0$, 形式化地此时
$$\dfrac{v_0 + v_{\lfloor n/2 \rfloor}}{2} + \dfrac 14 = 0 \iff v_0 + v_{\lfloor n/2 \rfloor} = \dfrac 12.$$
显然此时 $v_0$ 和 $v_{\lfloor n/2 \rfloor}$ 在同一个
$\mathbb R/\mathbb Z$ 的半圆内, 进而他们之间的所有点. 因此,
$v_{\lfloor n/2 \rfloor} \to v_{0} + \dfrac 12$ 时, $F$-值单调不降. ◻

```cpp
#include <bits/stdc++.h>
using namespace std;

void rotate(vector<int> t, int x);

void energy(int n, vector<int> v) {
    vector<int> id(n);
    iota(id.begin(), id.end(), 0);
    sort(id.begin(), id.end(), [&](int a, int b) { return v[a] < v[b]; });
    for (int i = 0; i < n / 2; i++)
        rotate({id[i + (n / 2)]},
               (v[id[i]] - v[id[i + n / 2]] + 75000) % 50000);
}
```
