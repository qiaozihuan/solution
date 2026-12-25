### 题意简述

给定 $n,m\le 1.5\times 10^{16}$，求满足 $1\le i\le n$、$1\le j\le m$ 且 $ij$ 为完全平方数的有序数对 $(i,j)$ 的个数。

记 $N=\max(n,m)$。本文先给出 $O(N^{2/5}(\log\log N)^{3/5})$ 的做法，再优化到 $O(N^{2/5}/\log^{4/5}N)$。两种做法都适用于一般的 $n,m$，不要求 $n=m$。复杂度按字长 RAM 模型计算，对小规模输入将对数因子视为至少一个常数。

### 公共推导

#### 将平方条件转化为互质点计数

先考虑一个合法数对 $(i,j)$。令 $d=\gcd(i,j)$，则 $i/d$ 与 $j/d$ 互质，乘积又是平方数，因此它们各自都是平方数。于是每个合法数对都有唯一表示

$$
i=da^2,\qquad j=db^2,\qquad \gcd(a,b)=1.
$$

反过来，这种表示一定给出合法数对。固定互质的 $(a,b)$ 后，可以选择的 $d$ 有 $\min(\lfloor n/a^2\rfloor,\lfloor m/b^2\rfloor)$ 个。

直接处理这个最小值不方便。我们用直线 $b=\alpha a$ 将平面分成两侧，其中 $\alpha=\sqrt{m/n}$。在 $b\le\alpha a$ 的一侧，有 $n/a^2\le m/b^2$，所以每个互质点的贡献都是 $\lfloor n/a^2\rfloor$。这就把问题变成了：固定 $a$，数出这条直线下方有多少个与 $a$ 互质的正整数 $b$。

定义

$$
g_\alpha(a)=\lfloor\alpha a\rfloor,\qquad
c_\alpha(a)=\sum_{1\le b\le\alpha a}[\gcd(a,b)=1].
$$

将 $1\le b\le\alpha a$ 按 $\gcd(a,b)$ 分类，便有 $g_\alpha(a)=\sum_{d\mid a}c_\alpha(a/d)$。下面用 $*$ 表示狄利克雷卷积，记 $\mathbf 1(a)=1$，则

$$
g_\alpha=c_\alpha*\mathbf 1,
\qquad c_\alpha=g_\alpha*\mu.
$$

令 $L=\lfloor\sqrt n\rfloor$，这一侧的答案为

$$
H(n,m)=\sum_{a=1}^{L}c_\alpha(a)\left\lfloor\frac n{a^2}\right\rfloor.
$$

交换 $n,m$ 后，可以同样求出另一侧。两侧都包含分界线，因此最后需要扣掉分界线上的重复贡献。设 $d_0=\gcd(n,m)$。当且仅当 $n/d_0=q_0^2$、$m/d_0=p_0^2$ 都是完全平方数时，分界线上存在互质点，且唯一的互质点是 $(q_0,p_0)$，它的贡献为 $d_0$。所以最终答案为 $H(n,m)+H(m,n)-E$，其中

$$
E=\begin{cases}
d_0,&n/d_0\text{ 与 }m/d_0\text{ 都是完全平方数},\\
0,&\text{否则}.
\end{cases}
$$

特别地，$n=m$ 时有 $c_\alpha=\varphi$，但一般斜率下的 $c_\alpha$ 不一定是积性函数。下面的算法只用到 $c_\alpha=g_\alpha*\mu$，因此不受这一限制。

接下来固定一侧，只讨论如何求 $H(n,m)$，以 $n$ 为这一侧的规模参数。

#### 精确计算斜线下的格点数

两种算法都需要计算格点前缀和 $F_\alpha(x)=\sum_{a=1}^{x}\lfloor\alpha a\rfloor$。如果直接用浮点数计算 $\lfloor\alpha a\rfloor$，当 $\alpha a$ 非常接近整数时就可能出错。我们先找一个有理数，在全部需要的位置上精确代替 $\alpha$。

取所有分母不超过 $L$、且不大于 $\alpha$ 的非负分数中最大的一个，记为 $p/q$。对任意 $1\le a\le L$，令 $z=\lfloor\alpha a\rfloor$，则 $z/a$ 也是一个符合要求的分数，所以

$$
\frac za\le\frac pq\le\alpha,
\qquad z\le\frac{pa}{q}\le\alpha a<z+1.
$$

这就证明了 $\lfloor pa/q\rfloor=\lfloor\alpha a\rfloor$，从而

$$
F_\alpha(x)=\sum_{i=0}^{x-1}\left\lfloor\frac{pi+p}{q}\right\rfloor.
$$

右侧是标准的类欧几里得求和。先提出分子系数和常数项中的整除部分；剩下的系数都小于分母时，交换横纵坐标，将问题转成分母更小的同类求和。代码中的 `floor_sum(len, mod, a, b)` 返回 $\sum_{i=0}^{\texttt{len}-1}\lfloor(ai+b)/\texttt{mod}\rfloor$，所以这里调用 `floor_sum(x, q, p, p)`。

有理下逼近可以用 Stern–Brocot 树求出。维护夹住 $\alpha$ 的相邻分数 $a/b$、$c/d$，满足 $bc-ad=1$。两者之间的任何分数，分母都至少是 $b+d$；因此当 $b+d>L$ 时，左端点就是答案。比较一个非负分数 $u/v$ 与 $\alpha$ 时，只需精确比较 $nu^2$ 与 $mv^2$。

连续向同一方向走时，用二分求出可以走多少步，而不逐个枚举中间分数。方向改变的次数为 $O(\log L)$，每次二分需要 $O(\log L)$ 次比较，因此预处理为 $O(\log^2N)$。代码中的 `slope` 完成这一过程。整数平方根也先用浮点数估计，再用整数比较修正；最终所有取整结果都由整数运算确定。

### 第一版：对互质点前缀和使用杜教筛

权值 $\lfloor n/a^2\rfloor$ 有许多相同的值。如果能快速求出 $c_\alpha$ 的前缀和，就可以把一段相同权值的贡献一次算完。记

$$
C_\alpha(x)=\sum_{a\le x}c_\alpha(a),\qquad
F_\alpha(x)=\sum_{a\le x}\lfloor\alpha a\rfloor.
$$

对 $g_\alpha=c_\alpha*\mathbf1$ 求前缀和，得到杜教筛递推式

$$
\begin{aligned}
F_\alpha(x)&=\sum_{d=1}^{x}C_\alpha\!\left(\left\lfloor\frac xd\right\rfloor\right),\\
C_\alpha(x)&=F_\alpha(x)-\sum_{d=2}^{x}C_\alpha\!\left(\left\lfloor\frac xd\right\rfloor\right).
\end{aligned}
$$

后一个求和可以按 $\lfloor x/d\rfloor$ 整除分块。在 $F_\alpha(x)$ 已知的情况下，计算一个新状态需要 $O(\sqrt x)$ 次操作。$F_\alpha(x)$ 则可以用类欧几里得在 $O(\log n)$ 时间内精确求出，使用上一节介绍的精确计算方法。

先预处理 $1\le a\le B$ 的 $c_\alpha(a)$。初始化数组 $h(a)=g_\alpha(a)$，再依次枚举质数 $p\le B$，按 $j=\lfloor B/p\rfloor,\ldots,1$ 倒序执行 $h(jp)\leftarrow h(jp)-h(j)$。处理完所有质数后，数组 $h$ 就是目标函数 $c_\alpha$。

这个筛法可以从卷积的角度理解。记 $\varepsilon(a)=[a=1]$ 为卷积单位元，$e_p(a)=[a=p]$。处理一个质数，等价于让当前函数卷积上 $\varepsilon-e_p$；倒序更新保证右侧使用的是处理这个质数之前的值。由于 $\mu=\prod_p(\varepsilon-e_p)$，所有质数处理完后就得到了 $g_\alpha*\mu$。这一筛法需要 $O(B\log\log B)$ 时间，再求前缀和即可得到小状态的 $C_\alpha$。

对于 $a\le B$，直接枚举并累计贡献。对于 $a>B$，从区间左端点 $l$ 出发，令 $v=\lfloor n/l^2\rfloor$，这一块的右端点就是 $r=\lfloor\sqrt{n/v}\rfloor$，贡献为 $v(C_\alpha(r)-C_\alpha(l-1))$。连续处理相邻块时，保留上一个右端点的前缀和即可。

复杂度分析的关键，是递归过程中究竟会出现哪些大状态。外层查询的位置形如 $\lfloor\sqrt{n/k}\rfloor$，而且

$$
\left\lfloor\frac{\lfloor\sqrt{n/k}\rfloor}{d}\right\rfloor
=\left\lfloor\sqrt{\frac n{kd^2}}\right\rfloor.
$$

因此递归始终留在同一类位置中。大于 $B$ 的不同状态至多有 $O(n/B^2)$ 个；将可能重复的状态也算进去，它们的整除分块总成本仍然不超过

$$
O\!\left(\sum_{k\le n/B^2}\left(\frac nk\right)^{1/4}\right)
=O\!\left(\frac n{B^{3/2}}\right).
$$

加上预处理和每个状态计算一次 $F_\alpha$，这一侧的时间复杂度为

$$
O\!\left(B\log\log B+\frac n{B^{3/2}}+\frac n{B^2}\log n+\log^2N\right).
$$

最后的 $O(\log^2N)$ 来自斜率的预处理。平衡前两项，应该取

$$
B=\Theta\!\left(\frac{n^{2/5}}{(\log\log n)^{2/5}}\right),
$$

于是得到 $O(n^{2/5}(\log\log n)^{3/5})$。第三项在这一取值下是低阶项。这里不能直接取 $B=n^{2/5}$ 后，就把筛法中的 $\log\log B$ 忽略掉：这个对数因子也要参与阈值的平衡。

实现中令 $\lambda=\max(1,\log\log\max(3,n))$，取 $B=\min(L,\lceil(n/\lambda)^{2/5}\rceil)$。大状态 $x$ 用 $\lfloor n/x^2\rfloor$ 作为数组下标记忆化；对于这里出现的端点，这个下标可以唯一确定 $x$，所以不需要哈希表。

#### 复杂度分析

第一版单侧的总时间为

$$
O\!\left(B\log\log B+\frac n{B^{3/2}}+\frac n{B^2}\log n+\log^2N\right).
$$

取 $B=\Theta(n^{2/5}/(\log\log n)^{2/5})$ 后，两侧合计时间为 $O(N^{2/5}(\log\log N)^{3/5})$。预处理数组占 $O(B)$ 空间，记忆化数组占 $O(n/B^2)$ 空间，总空间为 $O(N^{2/5}/(\log\log N)^{2/5})$。

#### 参考代码

以下为对应第一版做法的完整 GNU C++17 程序。

整数范围需要注意两点。首先，$F_\alpha(L)\le\alpha L^2\le\sqrt{nm}\le N$，所以格点前缀和可以用 `unsigned long long` 存储。其次，斜率比较中的平方乘法必须先转成 `__uint128_t`，两侧答案相加也用这个类型暂存，最后再按题意转为 `unsigned long long`。

```cpp
#include <bits/stdc++.h>
using namespace std;
using u64 = unsigned long long;
using u128 = __uint128_t;

u64 isqrt(u64 x) {
    u64 r = sqrtl((long double)x);
    while ((u128)(r + 1) * (r + 1) <= x) ++r;
    while ((u128)r * r > x) --r;
    return r;
}

// Stern-Brocot 树：求分母不超过 lim 的最大下逼近 p/q。
pair<u64, u64> slope(u64 n, u64 m, u64 lim) {
    u64 a = isqrt(m / n), b = 1, c = a + 1, d = 1;
    auto le = [&](u64 p, u64 q) {
        return (u128)n * p * p <= (u128)m * q * q;
    };
    auto eq = [&](u64 p, u64 q) {
        return (u128)n * p * p == (u128)m * q * q;
    };
    if (eq(a, b)) return {a, b};
    while (b + d <= lim) {
        if (le(a + c, b + d)) {
            u64 l = 1, r = (lim - b) / d;
            while (l < r) {
                u64 mid = (l + r + 1) / 2;
                if (le(a + mid * c, b + mid * d)) l = mid;
                else r = mid - 1;
            }
            a += l * c;
            b += l * d;
            if (eq(a, b)) return {a, b};
        } else {
            u64 l = 1, r = (lim - d) / b;
            while (l < r) {
                u64 mid = (l + r + 1) / 2;
                if (!le(c + mid * a, d + mid * b)) l = mid;
                else r = mid - 1;
            }
            c += l * a;
            d += l * b;
        }
    }
    return {a, b};
}

// 类欧几里得：求 sum_{i=0}^{len-1} floor((a*i+b)/mod)。
u64 floor_sum(u64 len, u64 mod, u64 a, u64 b) {
    u64 ans = 0;
    while (true) {
        if (a >= mod) {
            ans += (u128)len * (len - 1) / 2 * (a / mod);
            a %= mod;
        }
        if (b >= mod) {
            ans += (u128)len * (b / mod);
            b %= mod;
        }
        u64 y = a * len + b;
        if (y < mod) break;
        len = y / mod;
        b = y % mod;
        swap(a, mod);
    }
    return ans;
}

struct Solver {
    u64 n, m, lim;
    int B;
    u64 p, q;
    vector<u64> pref, memo;

    Solver(u64 n_, u64 m_) : n(n_), m(m_) {
        lim = isqrt(n);
        long double lambda = max(1.0L, logl(logl(max(3.0L, (long double)n))));
        B = min<u64>(lim, (u64)ceill(powl(n / lambda, 0.4L)));
        tie(p, q) = slope(n, m, lim);

        pref.resize(B + 1);
        for (int i = 1; i <= B; ++i)
            pref[i] = p * i / q;

        // 依次乘上 epsilon-e_p，得到 c = mu * g；必须倒序更新。
        vector<bool> composite(B + 1);
        for (int prime = 2; prime <= B; ++prime) {
            if (composite[prime]) continue;
            if (1LL * prime * prime <= B)
                for (int j = prime * prime; j <= B; j += prime)
                    composite[j] = true;
            for (int j = B / prime; j >= 1; --j)
                pref[j * prime] -= pref[j];
        }
        for (int i = 1; i <= B; ++i) pref[i] += pref[i - 1];
        memo.assign(n / ((u64)(B + 1) * (B + 1)) + 1, ULLONG_MAX);
    }

    // 所有大于 B 的递归参数都形如 floor(sqrt(n/k))。
    u64 sum(u64 x) {
        if (x <= (u64)B) return pref[x];
        u64 id = n / (x * x);
        u64 &ans = memo[id];
        if (ans != ULLONG_MAX) return ans;
        ans = floor_sum(x, q, p, p);
        for (u64 l = 2, r; l <= x; l = r + 1) {
            u64 v = x / l;
            r = x / v;
            ans -= (r - l + 1) * sum(v);
        }
        return ans;
    }

    u128 solve() {
        u128 ans = 0;
        for (int i = 1; i <= B; ++i)
            ans += (u128)(pref[i] - pref[i - 1]) * (n / ((u64)i * i));
        u64 last = pref[B];
        for (u64 l = B + 1, r; l <= lim; l = r + 1) {
            u64 v = n / (l * l);
            r = isqrt(n / v);
            u64 now = sum(r);
            ans += (u128)v * (now - last);
            last = now;
        }
        return ans;
    }
};

u64 solve(u64 n, u64 m) {
    u128 ans = Solver(n, m).solve();
    ans += Solver(m, n).solve();
    u64 g = gcd(n, m), a = isqrt(n / g), b = isqrt(m / g);
    if (a * a == n / g && b * b == m / g) ans -= g;
    return (u64)ans;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    u64 n, m;
    cin >> n >> m;
    cout << solve(n, m) << '\n';
    return 0;
}
```

### 第二版：在平方整除块上做卷积

第一版通过递归求出需要的前缀和。进一步优化时，我们直接维护这些位置之间的区间和，并在这个表示下计算 $c_\alpha=g_\alpha*\mu$。

令

$$
V=\{0\}\cup\left\{\left\lfloor\sqrt{n/k}\right\rfloor:1\le k\le n\right\},
$$

去重后升序排列为 $0=v_0<v_1<\cdots<v_t=L$。小于等于 $\lfloor n^{1/3}\rfloor$ 的位置都是端点；更大的端点只可能来自 $k\le n^{1/3}$，所以 $|V|=O(n^{1/3})$。前面已经证明，$V$ 对整除取下整封闭，即 $v\in V$ 时，$\lfloor v/d\rfloor$ 也在 $V$ 中。

对函数 $f$，存储每一块的和 $f_j=\sum_{v_{j-1}<a\le v_j}f(a)$。这里 $f_j$ 是数组中的块和，与函数单点值 $f(a)$ 要区分；前面的单点块中，两者才相同。块和与 $V$ 上的前缀和可以通过一次前缀求和或差分互相转换。

这个表示保留了计算答案所需的全部信息，因为 $\lfloor n/a^2\rfloor$ 在每个块中都是常数。只要求出 $c_\alpha$ 的块和，第 $j$ 块就贡献 $c_j\lfloor n/v_j^2\rfloor$。

它也足以支持下面的卷积算法。固定一个整数 $a$，一个输入块里的所有 $b$，其乘积 $ab$ 一定落在同一个输出块中。否则，设乘积跨过了输出端点 $v$，则 $\lfloor v/a\rfloor\in V$ 会成为原输入块内部的端点，与它是一个完整的块矛盾。

因此，固定 $a$ 处理一行乘积时，可以合并连续的输入块。具体地，预处理块和的前缀数组，以及每个位置之后的第一个非零块。找到下一个非零输入块 $j$ 后，先定位 $a v_j$ 所在的输出块，设其右端点为 $v$；所有一直到 $\lfloor v/a\rfloor$ 的输入块，都可以用一个前缀和之差一起贡献到这个输出块。然后跳过这整段，继续找下一个非零块。

这样，每次操作既跳过了零块，也处理完了一个输出块；这两种跳法同时存在，才是后面复杂度降低的原因。块和为零时直接跳过也不会出错，即使块内有正负抵消，因为整块都会乘上同一个 $f(a)$，并进入同一个输出块。

为了保证固定的操作数是单点，先把 $a=1$ 或 $b=1$ 的贡献直接算完，再按 $a\le wb$ 与 $a>wb$ 划分其余数对。前一侧固定 $a$，只需枚举到 $\sqrt{wL}$；后一侧固定 $b$，只需枚举到 $\sqrt{L/w}$。本文只使用 $w=1$ 和 $w=\Theta(\log n)$，所以这些范围渐近小于 $n^{1/3}$，都在单点块中。有限的小规模输入，代码会适当限制 $w$，保证这一条件始终成立。

定位块也不需要二分。设 $D=\lfloor n^{1/3}\rfloor$，对 $x\le D$ 直接返回编号 $x$；对于较大的 $x$，按 $\lfloor n/x^2\rfloor$ 建表即可在 $O(1)$ 时间内找到它所在的块。注意，对任意 $x$ 找到的是“包含 $x$ 的块”；只有 $x\in V$ 时，才能用这个编号查询精确的前缀和。上述算法中需要做前缀查询的位置都由整除封闭性保证属于 $V$。

#### 稀疏性如何降低块乘法的成本

下面证明我们需要的块乘法复杂度。假设去掉下标 $1$ 后，两个输入函数满足支撑前缀计数上界

$$
\#\{a\le x:f(a)\ne0,\ a>1\}=O(\delta_f x),\qquad
\#\{b\le x:g(b)\ne0,\ b>1\}=O(\delta_g x).
$$

其中 $\delta_f,\delta_g$ 表示非零项的稀疏程度。这里只需要前缀计数上界，不要求非零项在短区间中均匀分布。本题会用到 $\delta=1$ 和 $\delta=\Theta(1/\log n)$ 两种情况。

让两侧的划分比例与稀疏程度相匹配，即按 $\delta_f a\le\delta_g b$ 划分。令 $u=\delta_f a$、$v=\delta_g b$，则一侧变为 $u\le v$，且归一化后，横纵坐标前缀内的非零项数都至多是该前缀长度的常数倍。再记 $K=n(\delta_f\delta_g)^2$，则乘积对应的平方整除商为

$$
\frac n{a^2b^2}=\frac K{u^2v^2}.
$$

考虑 $u\le v$ 的一侧，固定一个有效行 $u$。选取阈值 $T\ge u$：在 $v\le T$ 的部分，至多访问 $O(T)$ 个非零输入块；在 $v>T$ 的部分，按照输出块计数，至多访问 $O(K/(u^2T^2))$ 个块。后一个上界来自这样一个事实：乘积大于某个值 $y$ 后，输出端点的数量至多为 $O(n/y^2)$。

令 $A=K^{1/5}$。当 $u\le A$ 时，取 $T=(K/u^2)^{1/3}\ge u$，一行成本就是 $O(K^{1/3}u^{-2/3})$。当 $u>A$ 时，直接从 $v=u$ 开始按输出块计数，一行成本为 $O(K/u^4)$。取整以及每行初始化带来的常数开销可以单独计入数组处理成本。

接下来按二进制区间对有效行求和。对于 $u\in[U,2U)$，由支撑前缀上界，这一段只有 $O(U)$ 个有效行。

- 在 $U\le A$ 的部分，每段成本为 $O(K^{1/3}U^{1/3})$，几何级数由最大的一段主导，总计 $O(K^{1/3}A^{1/3})=O(K^{2/5})$。
- 在 $U\ge A$ 的部分，每段成本为 $O(K/U^3)$，由最小的一段主导，总计 $O(K/A^3)=O(K^{2/5})$。

另一侧完全相同。加上前缀和、后继数组以及枚举行下标的成本，本文所用的块乘法满足

$$
O\!\left(n^{1/3}+n^{2/5}(\delta_f\delta_g)^{4/5}\right).
$$

这也说明了划分比例的重要性。当两个因子同样稀疏时，取 $w=1$；当第一个因子的密度为 $\Theta(1/\log n)$、第二个是稠密函数时，应取 $w=\Theta(\log n)$。后者使稀疏的一侧可以枚举更大的下标范围，从而平衡两侧成本。

现在，优化目标就很明确了：把 $\mu$ 改造成一个只在 $O(x/\log n)$ 个下标上非零的因子，再用它与 $g_\alpha$ 相乘。一次这样的乘法，就能将 $n^{2/5}$ 降到 $n^{2/5}/\log^{4/5}n$。

#### 去掉小质数，再构造稀疏的莫比乌斯因子

取 $s=\lfloor n^{1/16}\rfloor$，定义 $P=\prod_{p\le s}(\varepsilon-e_p)$，其中乘积遍历质数，所有乘法都是狄利克雷卷积。先计算 $R=\mathbf1*P$。

从质因数分解来看，$R(a)$ 等于 $a$ 没有不超过 $s$ 的质因子时的指示函数。这样的数称为 $s$-粗糙数，这里也把 $1$ 包含在内。因为已经去掉了小质数，除 $1$ 外的非零位置会变得稀疏。

计算 $R$ 很便宜。初始时常值函数 $\mathbf1$ 在端点 $v$ 的前缀和为 $v$；每次卷积上 $\varepsilon-e_p$，只需按端点从大到小执行

$$
S(v)\leftarrow S(v)-S(\lfloor v/p\rfloor).
$$

整除封闭性保证右侧位置存在，倒序保证读到旧值。每个质数需要 $O(|V|)$ 时间，所有小质数总共需要 $O(|V|\pi(s))$ 时间。

我们需要的是 $R$ 的卷积逆元。令 $U=R-\varepsilon$，则 $U$ 的非零下标都大于 $s$，而 $(s+1)^8>\sqrt n$。所以截断到 $L$ 以内后，八个非零下标的乘积已经超出范围，也就是 $U^8=0$。这使得逆元可以用一个固定次数的多项式得到：

$$
\mu_s=R^{-1}
=(\varepsilon-U)*(\varepsilon+U^2)*(\varepsilon+U^4).
$$

这个等式可以直接验证：右侧再乘上 $\varepsilon+U$，依次得到 $\varepsilon-U^2$、$\varepsilon-U^4$、$\varepsilon-U^8=\varepsilon$。因此只需先计算 $U^2,U^4$，再做两次乘法，一共四次块乘法就能构造出 $\mu_s$。

另一方面，从 Euler 乘积可知 $\mu_s(a)=\mu(a)R(a)$：它就是只保留粗糙数下标的莫比乌斯函数。这里的 $\mu(a)R(a)$ 是逐点相乘，不是卷积。构造过程中的所有中间函数也只可能在粗糙数下标上非零，因此四次乘法的两个输入都保持稀疏。

还需要证明这种稀疏性是确定的计数上界。对 $1<a\le x\le L$ 的粗糙数，取其最大质因子 $p$，写成 $a=bp$。由质数计数上界 $\pi(y)=O(y/\log y)$，放宽对 $p$ 的限制后，有

$$
\begin{aligned}
\#\{1<a\le x:R(a)=1\}
&\le\sum_{\substack{b\le x/s\\R(b)=1}}\pi(x/b)\\
&=O\!\left(\frac x{\log s}\sum_{\substack{b\le L\\R(b)=1}}\frac1b\right).
\end{aligned}
$$

对于渐近分析中的 $s\ge2$，求和里的 $x/b\ge s$，所以可以统一用 $\log s$ 作为分母。再由 Mertens 乘积估计，

$$
\sum_{\substack{b\le L\\R(b)=1}}\frac1b
\le\prod_{s<p\le L}\left(1-\frac1p\right)^{-1}
=O\!\left(\frac{\log L}{\log s}\right)=O(1).
$$

因此，去掉下标 $1$ 后，粗糙数的支撑前缀计数为 $O(x/\log s)=O(x/\log n)$。小规模的 $s=1$ 直接由代码处理，不影响渐近复杂度。这个证明没有使用随机分布或短区间均匀性的假设。

由块乘法的分析，构造 $\mu_s$ 的四次乘法分别需要 $O(n^{1/3}+n^{2/5}/\log^{8/5}n)$ 时间。接着计算

$$
T=\mu_s*g_\alpha,\qquad c_\alpha=T*P.
$$

其中 $\mu_s*g_\alpha$ 是一次稀疏因子与稠密因子的乘法，成本为 $O(n^{1/3}+n^{2/5}/\log^{4/5}n)$。最后的 $T*P$ 仍然逐个小质数进行前缀更新。因为 $\mu_s*P=\mu$，最终结果正是 $c_\alpha$。整个过程只对莫比乌斯因子使用 Euler 乘积，不要求 $g_\alpha$ 具有积性。

代码取 $w=\lceil\prod_{p\le s}p/(p-1)\rceil$ 作为最后一次乘法的划分比例。由同一个 Mertens 估计，它是 $\Theta(\log s)=\Theta(\log n)$，符合前面的复杂度证明。为保证有限小规模下枚举到的操作数都是单点块，再将它限制到不超过 $\lfloor D^2/L\rfloor$；当 $n$ 足够大时，这个限制不会生效。

最后，在所有端点处用类欧几里得初始化 $g_\alpha$ 的前缀和，再差分为块和，成本为 $O(n^{1/3}\log n)$。求出 $c_\alpha$ 后按每块的权值累加，便得到 $H(n,m)$。交换参数再计算另一侧，扣掉已经推导出的重复贡献即可。

#### 复杂度分析

第二版的主要成本有三部分：一次稀疏与稠密因子的块乘法、两轮小质数前缀更新，以及初始化 $g_\alpha$。其中，小质数更新的成本为

$$
O(|V|\pi(s))
=O\!\left(\frac{n^{1/3+1/16}}{\log n}\right)
=O\!\left(\frac{n^{19/48}}{\log n}\right).
$$

四次构造逆元的稀疏乘法不超过最后一次乘法的量级，所以单侧总时间为

$$
O\!\left(
\frac{n^{2/5}}{\log^{4/5}n}
+\frac{n^{19/48}}{\log n}
+n^{1/3}\log n
+\log^2N
\right).
$$

由于 $19/48<2/5$、$1/3<2/5$，两侧合计为 $O(N^{2/5}/\log^{4/5}N)$，即 $O(N^{2/5}\log^{-0.8}N)$。始终只维护常数个块数组，空间为 $O(N^{1/3})$。

#### 参考代码

以下为对应第二版做法的完整 GNU C++17 程序。

第二版的中间卷积可能带负号，因此块数组使用有符号的 `__int128_t`。截断范围内，一个粗糙数至多有七个质因子，按重数计算也是如此；逆元多项式的次数又不超过七，因此中间系数的绝对值有与 $n$ 无关的常数上界。再结合 $L\le 122474487$ 和上述格点前缀和上界，128 位整数足以容纳这些中间计算。

```cpp
#include <bits/stdc++.h>
using namespace std;
using u64 = unsigned long long;
using u128 = __uint128_t;

u64 isqrt(u64 x) {
    u64 r = sqrtl((long double)x);
    while ((u128)(r + 1) * (r + 1) <= x) ++r;
    while ((u128)r * r > x) --r;
    return r;
}

// Stern-Brocot 树：求分母不超过 lim 的最大下逼近 p/q。
pair<u64, u64> slope(u64 n, u64 m, u64 lim) {
    u64 a = isqrt(m / n), b = 1, c = a + 1, d = 1;
    auto le = [&](u64 p, u64 q) {
        return (u128)n * p * p <= (u128)m * q * q;
    };
    auto eq = [&](u64 p, u64 q) {
        return (u128)n * p * p == (u128)m * q * q;
    };
    if (eq(a, b)) return {a, b};
    while (b + d <= lim) {
        if (le(a + c, b + d)) {
            u64 l = 1, r = (lim - b) / d;
            while (l < r) {
                u64 mid = (l + r + 1) / 2;
                if (le(a + mid * c, b + mid * d)) l = mid;
                else r = mid - 1;
            }
            a += l * c;
            b += l * d;
            if (eq(a, b)) return {a, b};
        } else {
            u64 l = 1, r = (lim - d) / b;
            while (l < r) {
                u64 mid = (l + r + 1) / 2;
                if (!le(c + mid * a, d + mid * b)) l = mid;
                else r = mid - 1;
            }
            c += l * a;
            d += l * b;
        }
    }
    return {a, b};
}

// 类欧几里得：求 sum_{i=0}^{len-1} floor((a*i+b)/mod)。
u64 floor_sum(u64 len, u64 mod, u64 a, u64 b) {
    u64 ans = 0;
    while (true) {
        if (a >= mod) {
            ans += (u128)len * (len - 1) / 2 * (a / mod);
            a %= mod;
        }
        if (b >= mod) {
            ans += (u128)len * (b / mod);
            b %= mod;
        }
        u64 y = a * len + b;
        if (y < mod) break;
        len = y / mod;
        b = y % mod;
        swap(a, mod);
    }
    return ans;
}

using i128 = __int128_t;
using Vec = vector<i128>;

struct Blocks {
    u64 n, lim;
    int cut;
    vector<u64> val;
    vector<int> high;

    explicit Blocks(u64 n_) : n(n_), lim(isqrt(n)) {
        cut = (int)cbrtl((long double)n);
        while ((u128)(cut + 1) * (cut + 1) * (cut + 1) <= n) ++cut;
        while ((u128)cut * cut * cut > n) --cut;
        val.reserve(2 * cut + 2);
        // 小端点逐个存储，大端点按 k 倒序枚举，同时建立定位表。
        for (int i = 0; i <= cut; ++i) val.push_back(i);
        int top = n / ((u64)(cut + 1) * (cut + 1));
        high.resize(top + 1);
        for (int k = top; k >= 1; --k) {
            u64 x = isqrt(n / k);
            if (x != val.back()) val.push_back(x);
            high[k] = (int)val.size() - 1;
        }
    }

    // 返回 x 所在块的编号；若 x 是端点，也就是前缀和下标。
    int id(u64 x) const {
        if (x <= (u64)cut) return (int)x;
        return high[n / (x * x)];
    }

    // 计算狄利克雷卷积的块和，按 a <= w*b 与 a > w*b 划分。
    // 两个稀疏因子取 w=1；f 稀疏、g 稠密时取 w 为 log(n) 量级。
    Vec mul(const Vec &f, const Vec &g, u64 w = 1) const {
        int z = (int)val.size();
        w = max<u64>(1, min<u64>(w, (u64)cut * cut / lim));
        Vec h(z), pf(z), pg(z);
        vector<int> nf(z + 1, z), ng(z + 1, z);
        for (int i = 1; i < z; ++i) {
            pf[i] = pf[i - 1] + f[i];
            pg[i] = pg[i - 1] + g[i];
            h[i] = f[1] * g[i] + g[1] * f[i];
        }
        // 下标 1 的项已单独计入，其中 (1,1) 只能算一次。
        h[1] -= f[1] * g[1];
        for (int i = z - 1; i >= 1; --i) {
            nf[i] = f[i] ? i : nf[i + 1];
            ng[i] = g[i] ? i : ng[i + 1];
        }
        auto row = [&](u64 a, u64 lo, i128 coef,
                       const Vec &pref, const vector<int> &nxt) {
            lo = max<u64>(lo, 2);
            u64 hi = lim / a;
            if (lo > hi) return;
            int end = id(hi), j = nxt[id(lo)];
            while (j <= end) {
                int out = id(a * val[j]);
                // 合并所有乘以 a 后仍然落在 out 中的输入块。
                int r = id(val[out] / a);
                h[out] += coef * (pref[r] - pref[j - 1]);
                j = nxt[r + 1];
            }
        };
        for (u64 a = 2, end = isqrt(w * lim); a <= end; ++a)
            if (f[a]) row(a, (a + w - 1) / w, f[a], pg, ng);
        for (u64 b = 2, end = isqrt(lim / w); b <= end; ++b)
            if (g[b]) row(b, w * b + 1, g[b], pf, nf);
        return h;
    }

    // 在前缀和表示下乘上 epsilon-e_p，倒序保留右侧的旧值。
    void remove_prime(Vec &pref, u64 p) const {
        for (int i = (int)val.size() - 1; i >= 1; --i)
            pref[i] -= pref[id(val[i] / p)];
    }

    Vec rough_mobius(const vector<int> &primes) const {
        Vec u(val.begin(), val.end());
        for (int p : primes) remove_prime(u, p);
        for (int i = (int)u.size() - 1; i >= 1; --i) u[i] -= u[i - 1];
        --u[1];

        // 截断到 lim 后 U^8=0，故逆元为 (1-U)(1+U^2)(1+U^4)。
        Vec u2 = mul(u, u);
        Vec u4 = mul(u2, u2);
        for (auto &x : u) x = -x;
        ++u[1];
        ++u2[1];
        ++u4[1];
        Vec t = mul(u, u2);
        return mul(t, u4);
    }
};

u128 half_answer(u64 n, u64 m) {
    Blocks b(n);
    u64 s = isqrt(isqrt(isqrt(isqrt(n))));
    vector<int> primes;
    vector<bool> vis(s + 1);
    for (u64 p = 2; p <= s; ++p) {
        if (vis[p]) continue;
        primes.push_back((int)p);
        for (u64 j = p * p; j <= s; j += p) vis[j] = true;
    }
    Vec mu = b.rough_mobius(primes);
    auto [p, q] = slope(n, m, b.lim);
    Vec g(b.val.size());
    u64 last = 0;
    for (int i = 1; i < (int)b.val.size(); ++i) {
        u64 now = floor_sum(b.val[i], q, p, p);
        g[i] = (i128)now - last;
        last = now;
    }
    long double inv_density = 1;
    for (int p0 : primes) inv_density *= (long double)p0 / (p0 - 1);
    u64 w = max<u64>(1, (u64)ceill(inv_density));
    Vec c = b.mul(mu, g, w);
    for (int i = 1; i < (int)c.size(); ++i) c[i] += c[i - 1];
    for (int p0 : primes) b.remove_prime(c, p0);
    u128 ans = 0;
    for (int i = 1; i < (int)c.size(); ++i)
        ans += (u128)(c[i] - c[i - 1]) * (n / (b.val[i] * b.val[i]));
    return ans;
}

u64 solve_sparse(u64 n, u64 m) {
    u128 ans = half_answer(n, m) + half_answer(m, n);
    u64 g = gcd(n, m), a = isqrt(n / g), b = isqrt(m / g);
    if (a * a == n / g && b * b == m / g) ans -= g;
    return (u64)ans;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    u64 n, m;
    cin >> n >> m;
    cout << solve_sparse(n, m) << '\n';
    return 0;
}
```

### 复杂度对照

| 做法 | 时间复杂度 | 空间复杂度 |
| :--- | :--- | :--- |
| 预处理加杜教筛 | $O(N^{2/5}(\log\log N)^{3/5})$ | $O(N^{2/5}/(\log\log N)^{2/5})$ |
| 粗糙数稀疏化加块乘法 | $O(N^{2/5}/\log^{4/5}N)$ | $O(N^{1/3})$ |

### 验证与参考

本文的块和表示、取消小质数贡献及跳过零贡献的思路参考了 negiizhao 的 [OI 中常用数论函数求和法的简化陈述](https://negiizhao.blog.uoj.ac/blog/7165) 和 [OI 积性函数求和传统做法的最后一块拼图](https://negiizhao.blog.uoj.ac/blog/8961)。这里针对平方整除块重新推导了乘法成本，并将稀疏莫比乌斯因子用于一般斜率的非积性函数。
