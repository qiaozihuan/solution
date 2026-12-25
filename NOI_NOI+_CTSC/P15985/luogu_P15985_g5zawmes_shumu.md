## 题意简述

有 $n$ 个玩家，每次让当前分数最小的玩家掷一次 $k$ 面骰子，并把点数加到他的分数上。若有玩家分数达到 $m$，游戏立即结束。

要求游戏行动次数的期望，对 $10^9+7$ 取模。

## 思路

直接模拟状态肯定不行，因为每个人的分数都会变化，而且还有并列最小随机选择的问题。

一个比较自然的想法是：由于每次一定选当前分数最小的人，所以整个过程其实是按分数从小到大一层一层推进的。比如所有还在 $0$ 分的人会先行动，之后才可能轮到 $1$ 分、$2$ 分的人。

于是可以先只看单个玩家。

设 $f_i$ 表示一个玩家在自己还没有获胜前，曾经到达过分数 $i$ 的概率。显然：

$$
f_0=1
$$

对于 $i>0$，玩家到达 $i$，一定是从 $i-1,i-2,\dots,i-k$ 中某个分数掷过来的，所以有：

$$
f_i=\frac{f_{i-1}+f_{i-2}+\cdots+f_{i-k}}{k}
$$

其中下标小于 $0$ 的项看作 $0$。这个式子可以用滑动窗口维护，做到 $O(m)$。

接着考虑某个玩家如果当前分数是 $i$，有多少种点数会让他直接获胜。

需要满足：

$$
i+d\ge m
$$

其中 $1\le d\le k$。所以获胜点数个数为：

$$
c_i=\max(0,i+k-m+1)
$$

从分数 $i$ 直接获胜的概率就是：

$$
q_i=\frac{c_i}{k}
$$

设 $g_i$ 表示单个玩家最后一次行动前的分数恰好是 $i$ 的概率，也就是从 $i$ 掷骰后获胜的概率：

$$
g_i=f_iq_i
$$

再设：

$$
s_i=\sum_{j=i}^{m-1}g_j
$$

那么 $s_i$ 表示单个玩家最后一次行动前的分数至少为 $i$ 的概率。

现在把 $n$ 个玩家合起来看。游戏在哪一层分数结束，取决于所有玩家的“最后一次行动前分数”的最小值。

如果游戏恰好在分数 $i$ 这一层结束，那么概率为：

$$
s_i^n-s_{i+1}^n
$$

因为这表示所有玩家的最后一次行动前分数都至少是 $i$，且至少有一个玩家恰好是 $i$。

对于 $c_i>0$ 的分数层，设这一层实际进行了 $X_i$ 次行动。每次从分数 $i$ 掷骰，获胜概率都是 $q_i$。而这一层如果产生获胜，成功次数一定恰好是 $1$。所以有：

$$
\mathbb E[X_i]\cdot q_i=s_i^n-s_{i+1}^n
$$

于是：

$$
\mathbb E[X_i]=\frac{s_i^n-s_{i+1}^n}{q_i}
$$

也就是：

$$
\mathbb E[X_i]=(s_i^n-s_{i+1}^n)\cdot \frac{k}{c_i}
$$

还有一种情况是 $c_i=0$。这说明从分数 $i$ 不可能直接获胜，所以只要某个玩家曾到达 $i$，这次行动就一定会发生。因此这一层的期望贡献是：

$$
n f_i
$$

把所有分数层的贡献加起来就是答案：

$$
\sum_{i=0}^{m-1}
\begin{cases}
n f_i,& c_i=0\\
(s_i^n-s_{i+1}^n)\cdot \frac{k}{c_i},& c_i>0
\end{cases}
$$

所有除法都在模意义下用逆元处理。

## 复杂度

滑动窗口求 $f_i$ 是 $O(m)$。

每个分数层需要快速幂计算 $s_i^n$，预处理逆元这里直接用快速幂，所以总时间复杂度为：

$$
O(m\log n+k\log M)
$$

空间复杂度为：

$$
O(m+k)
$$

其中 $M=10^9+7$。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MOD = 1000000007;
const int MAXN = 1000005;

int hit[MAXN], endAt[MAXN], suffixSum[MAXN], inv[MAXN];

long long powerMod(long long a, long long b) {
    long long res = 1;
    while (b) {
        if (b & 1) {
            res = res * a % MOD;
        }
        a = a * a % MOD;
        b >>= 1;
    }
    return res;
}

int addMod(int a, int b) {
    a += b;
    if (a >= MOD) {
        a -= MOD;
    }
    return a;
}

int subMod(int a, int b) {
    a -= b;
    if (a < 0) {
        a += MOD;
    }
    return a;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, k, m;
    cin >> n >> k >> m;

    int invK = (int)powerMod(k, MOD - 2);

    hit[0] = 1;
    int windowSum = 1;

    for (int i = 1; i < m; ++i) {
        hit[i] = (long long)windowSum * invK % MOD;
        windowSum = addMod(windowSum, hit[i]);
        if (i - k >= 0) {
            windowSum = subMod(windowSum, hit[i - k]);
        }
    }

    for (int i = 1; i <= k; ++i) {
        inv[i] = (int)powerMod(i, MOD - 2);
    }

    for (int i = 0; i < m; ++i) {
        int win = max(0, i + k - m + 1);
        endAt[i] = (long long)hit[i] * win % MOD * invK % MOD;
    }

    for (int i = m - 1; i >= 0; --i) {
        suffixSum[i] = addMod(suffixSum[i + 1], endAt[i]);
    }

    int ans = 0;
    for (int i = 0; i < m; ++i) {
        int win = max(0, i + k - m + 1);

        if (win == 0) {
            ans = (ans + (long long)n * hit[i]) % MOD;
        } else {
            int now = subMod(powerMod(suffixSum[i], n), powerMod(suffixSum[i + 1], n));
            int coef = (long long)k * inv[win] % MOD;
            ans = (ans + (long long)now * coef) % MOD;
        }
    }

    cout << ans << '\n';
    return 0;
}
```
:::info[AI 使用说明]
写作完成后，使用 ChatGPT 润色了部分段落表述并优化了代码可读性
:::
