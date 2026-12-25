> 打模拟赛看到这道题的时候真是两眼一黑，为什么这道题会放到 NOIP 模拟赛的 T2 啊，场上一百多支队伍只有十支队伍切掉了。不过这道题确实不错，只是我这个蒟蒻实在太菜了不会写……

题目链接：[P8136 [ICPC 2020 WF] Quests](https://www.luogu.com.cn/problem/P8136)

::::info[推导过程]

我们先假设一个任务的参数是 $(x_i, d_i)$，而当我们完成这个任务的时候，会获得以下两种奖励之一：

* 如果当前等级小于 $d_i$，获得 $cx_i$ XP。

* 否则获得 $x_i$ XP。

我们可以注意到，无论任务顺序如何，每个任务至少都会获得 $x_i$ XP。

因此，所有任务的基础 XP 总和是：

$$S = \sum_{i=1}^{n} x_i$$

而当一个任务拿到倍增奖励时，便会额外获得 $cx_i - x_i = (c - 1)x_i$ XP，因此，我们最终的答案可以写成：

$$S + (c - 1)\sum_{i \in A} x_i$$

其中 $A$ 表示拿到了倍增奖励的任务集合。

因为 $c - 1$ 是固定的正数，并不会影响答案，因此我们只需要考虑**选择一个任务集合 $A$，使得其中任务的 $x_i$ 之和最大，并且这些任务能够全部拿到倍增奖励**。

- - - 

既然问题是围绕**倍增奖励**的，那么我们可以想到去思考一个任务什么时候能拿到倍增奖励。

我们假设当前已经获得了 $s$ XP。那么当前的等级就是：

$$L = \left\lfloor\frac{s}{v}\right\rfloor$$

而如果任务 $i$ 要拿到倍增奖励，需要 $L < d_i$，代入等级表达式也就是：

$$\left\lfloor\frac{s}{v}\right\rfloor < d_i$$

并且由于 $s, v, d_i$ 都是整数，这就等价于：

$$s < vd_i$$

也就是说，如果任务 $i$ 想要拿到倍增激励，那么在 $i$ 之前已经获得的 XP 必须严格小于 $vd_i$。

因此，如果我们设任务 $i$ 前面已经完成的、同样拿到倍增奖励的任务的基础 XP 总和为 $t$，那么必须满足：

$$ct < vd_i \tag{2}$$

现在我们将问题转换为了：给定若干个任务，每个任务的耗时为 $cx_i$，要求任务 $i$ 开始时的累计耗时小于 $vd_i$，求最多能选出多少总 $x_i$。

回到等式 $(2)$，我们考虑我们在这个不等式两边同时加上 $cx_i$，此时等式变为：

$$ct+cx_i<vd_i+cx_i$$

$$\Rightarrow c(t+x_i)<vd_i+cx_i$$

我们不妨定义 $k_i = vd_i + cx_i$。我们发现这是个经典的调度问题，在这里完成每个任务所需的时间是 $cx_i$，每个任务的截至时间是 $k_i$，而根据经验，我们可以知道这类题的结论是“按照截至时间升序排序”。下面我来简单证明一下这个结论。

:::info[证明]
套路地，我们考虑利用**邻项交换**来证明。

我们假设有两个相邻任务 $A, B$，它们满足：

$$k_A \le k_B$$

但是现在排列成了：$B, A$。

假设它们开始之前已经获得了 $s$ XP，而原来的顺序能够完成，说明：

$$s + cx_B + cx_A < k_A$$

现在我们把排列交换成：$A, B$。

* 先看任务 $A$：
  完成 $A$ 时的 XP 为：

  $$s + cx_A$$

  很显然，有：

  $$s + cx_A < s + cx_B + cx_A < k_A$$

  所以 $A$ 能够完成。

* 再看任务 $B$：

  完成 $B$ 时的 XP 为：

  $$s + cx_A + cx_B$$

  我们可以看到，这和原来两个任务全部完成后的 XP 一样。

  而原来我们已经知道：$s+cx_B+cx_A<k_A\le k_B$。

  所以 $B$ 也能够完成。

因此，原来能够完成的 $B,A$，交换成 $A,B$ 之后，仍然能够完成。

我们不断交换这样的逆序对，最终就能得到：

$$k_1 \le k_2 \le \dots \le k_n$$

而且不会破坏原本可行的任务集合。   

于是我们就证明了排序的正确性。
:::

- - -

经过简单的思考可以发现，我们不能只依靠一个简单的贪心策略或者每次撤销一个任务的规则来保证最优。

而这个问题的本质其实是要求：从一些数中选出若干个数，使得它们的和不超过某个限制，并且尽可能接近这个限制。

我们可以发现这其实就是背包中的经典子集和问题。

我们已经知道任务按照 $k_i$ 从小到大排序，接下来依次考虑每个任务。

- - -

我们最终要求的是：$\max \sum x_i$，所以我们可以自然地想到定义：

$$\boxed{dp_{i,s}}$$

表示考虑前 $i$ 个任务，选出一些任务，使得这些任务都能获得倍增奖励，并且这些任务的 $x$ 的基础 XP 的总和恰好为 $s$，那么这个状态是否可行。

下面我们来考虑状态转移。

现在我们已经处理完前 $i-1$ 个任务，准备处理第 $i$ 个任务。

我们设当前任务的参数为：$(x_i,d_i)$。

那么我们有两种选择。

* 不选任务 $i$。

  那么之前所有方案都保留，也就是说总和不变，所以：
  
  $$dp_{i,s}\leftarrow dp_{i-1,s}$$

* 选择当前任务 $i$。

  我们假设前 $i-1$ 个任务中，我们已经选了一些任务，它们的 $x$ 总和为 $t$。

  因为这些任务全部获得了倍增奖励，所以当前实际 XP 为 $ct$。

  现在我们想选择当前任务 $i$，就必须保证它能满足限制 $ct<vd_i$。那么转移是：

  $$dp_{i,t+x_i}=1$$

因为我们设计 DP 状态时，希望用一个下标表示当前方案的总和，因此我们设 $s=t+x_i$，所以 $t=s-x_i$，再将它代入原来的限制：

$$c(s-x_i)<vd_i$$

$$\Rightarrow cs<vd_i+cx_i$$

再将 $k_i=vd_i+cx_i$ 代入，得：

$$cs<k_i$$

进一步，由于 $s,c,k_i$ 都是整数：

$$cs\le k_i-1$$

$$ \Rightarrow s\le\left\lfloor\frac{k_i-1}{c}\right\rfloor$$

我们令 $limit_i=\left\lfloor\frac{k_i-1}{c}\right\rfloor$，那么总的转移就是：

$$dp_{i,s} = dp_{i - 1,s} \lor (s \ge x_i \land s \le limit_i \land dp_{i - 1,s - x_i})$$

我们发现 $dp_i$ 只依赖 $dp_{i-1}$ 的状态，因此我们可以用滚动数组优化空间，开成一维数组。而由于我们考虑 $i$ 的时候需要上一层 $i-1$ 的状态，因此需要倒序进行 DP 更新。

我们考虑边界情况，根据状态转移可以知道我们需要考虑 $dp_0$。很明显有 $dp_0=1$，表示一个任务都不选，获得的基础 XP 总和为 $0$，这当然是可行的。

那么我们转移部分的代码就是

```cpp line-numbers
for (int s = limit; s >= x; --s)
{
    dp[s] |= dp[s - x];
}
```

但我们发现，普通 DP 的复杂度是：

$$O(nX)$$

其中 $X$ 为所有任务 $x_i$ 的最大总和，也就是说，$X=\sum x_i\le 2000\times2000=4\times10^6$。

复杂度最大是：$2000\times4\times10^6=8\times10^9$，因为还有神秘常数和缓存命中率等因素影响实际运行效率，$10$ 秒的时限对于这个 DP 转移来说并不充裕，因此我们可以考虑一下优化。

- - -

观察状态转移，我们可以思考到用 bitset 优化。我们用 bitset 表示 DP 数组，可以发现，原数组中的 $dp_{s-x}$ 我们可以通过 $s$ 左移 $x$ 位实现，因此用 bitset 优化后的代码实现就是 `dp |= dp << x`。

但是这行代码我们只考虑了选择当前任务会不会增加 $x$，并没有考虑上限 $s\le limit$，所以我们必须再加入一个限制。

具体地，我们再创建一个 bitset，规定：

$$mask_s=
\begin{cases}
1 & 0\le s\le limit\\
0 & s>limit
\end{cases}$$

我们可以用这个它来判断一个新状态是否满足 $s\le limit$。我们只需要 `(dp << x) & mask`，就可以满足限制。

这个正确性很显然，基础的位运算知识，这里就不再解释了。
::::


:::info[复杂度分析]
使用 bitset 优化之后，我们的时间复杂度就成功降到了：

$$O\left(\frac{nX}{w}\right)$$

可以通过这道题。

空间复杂度就不用多说了，这道题的空间限制这么大一般来说不会爆的。
:::

::::success[参考代码]
```cpp line-numbers
#include <bits/stdc++.h>

#define ll long long

using namespace std;

const int N = 2010;
const int X = 2010;
const int MAX = N * X;


int n, v, c, sum;

struct node
{
    int x; ll k;
    bool operator < (const node &other) const
    {
        return k < other.k;
    }
} a[N];

bitset <MAX> dp, mask;

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);

    cin >> n >> v >> c;

    for (register int i = 1; i <= n; ++i)
    {
        int x, d; cin >> x >> d;
        a[i].x = x;
        a[i].k = 1ll * v * d + 1ll * c * x;
        sum += x;
    }

    sort(a + 1, a + 1 + n);

    dp[0] = 1;

    int last = -1;

    for (register int i = 1; i <= n; ++i)
    {
        int limit = min(1ll * sum, (a[i].k - 1) / c);

        for (register int j = last + 1; j <= limit; ++j) mask[j] = 1;

        last = limit;

        dp |= (dp << a[i].x) & mask;
    }

    int ans = 0;

    for (register int i = sum; i >= 0; --i)
    {
        if (dp[i]) { ans = i; break; }
    }

    cout << 1ll * sum + 1ll * (c - 1) * ans << endl;

    return 0;
}
```
:::warning[说明]

对于

$$mask_j=
\begin{cases}
1 & j\le limit\\
0 & j>limit
\end{cases}$$

由于任务已经按照 $k_i$ 排序，所以 $limit$ 也是单调不降的。

因此，$mask$ 不需要每次清空，之前已经设置成 $1$ 的位置不需要重复设置，只需要把新增的区间补上即可。

代码中的 $last$ 就是上一次已经扩展到的位置。

- - -

对于代码中的 `int limit = min(1ll * sum, (a[i].k - 1) / c)`，虽然我们推出了：

$$s\le \left\lfloor\frac{k_i-1}{c}\right\rfloor$$

进而得出了：

$$limit=\left\lfloor\frac{k_i-1}{c}\right\rfloor$$

但是我们还有一个客观限制：

$$0\le s\le sum$$

其中，$sum=\sum_{i=1}^{n}x_i$，因此：

$$s\le\min\left(sum,\left\lfloor\frac{k_i-1}{c}\right\rfloor\right)$$
:::
::::

以上是本文的全部内容，感谢您的耐心，希望本篇文章对您有所帮助。
