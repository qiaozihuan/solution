显然，对于任意 $[l, r]$，有 $f(l, r) \le \max_{i=l}^r a_i$。

可以证明若 $r - l + 3 \ge \log V$，那么 $f(l, r) = \max_{i=l}^r a_i$。

:::success[证明]{open}

设最大值为 $m$，那么考虑找到另外一个数 $b$，然后构造：

$$
m \ominus (b \ominus a_l \ominus \dots \ominus a_r)
$$

其中后面 $a_i$ 不含 $m, b$。简记这样的式子为 $g(m, b)$。

对于一个 $m$ 中的二进制位 $2^i$，容易发现这种构造中没有 $2^i$ 当且仅当这 $r - l + 1$ 个数中，仅有 $m, b$ 含有这一个二进制位。除去 $m$ 的话，相当于 $b$ 独占了这一个二进制位。

二进制位只有 $\log V$ 个，所以至多有 $\log V$ 个数独占了一些二进制位。若区间长度 $\ge \log V + 2$，那么必定有一个 $b$ 没有独占任何一个二进制位。此时 $f(l, r)$ 即可取到最大值 $m$。

:::

求出所有区间最大值之和是容易的。因此我们只需对所有长度 $\le \log V + 1$ 进行额外处理。

假设固定区间左端点 $l$，我们要对 $r \in [l + 1, l + \log V]$ 从左往右进行处理。显然 $l = r$ 时 $f(l, r) = a_l$。

仍然考虑选择恰当的 $m, b$。可以证明存在最优解形如 $g(m, b)$。

:::success[证明]{open}

假设在最优解中运算的顺序为 $a \ominus b$，如果左侧的 $a$ 仍然能拆成 $c \ominus d$ 的形式，那么我们把式子换成 $c \ominus (b \ominus d)$，对于每一位，答案都不会变小。

如果右侧的 $b$ 能拆成 $c \ominus (d \ominus e)$ 的形式，那么把 $b$ 换成 $(c \ominus d) \ominus e$，对于每一位，$b$ 都会不会变大。

所以，可以把最优解调整成 $g(m, b)$ 的结构。

:::

此时，我们选择的 $m$ 不一定是区间的最大值，但是它的最高位和最大值的最高位是一样的。当区间长度为 $2$ 时这是显然的。在区间长度 $\ge 3$ 时，如果我们选择了含最高位的数作为 $m$，那么一定存在一个 $b$ 使得 $g(m, b)$ 含有最高位。

假设我们固定了 $m$，此时要找到一个恰当的 $b$。如果存在某个 $m \cap b = 0$，那么取这个 $b$ 显然最优。否则，我们从对 $m$ 的二进制位从高到低枚举，如果某个一位 $2^i$ 只有 $m$ 和某个别的数 $b'$ 有值，并且这也是 $m, b'$ 的公共最大位时，那么，$g(m, b) \in (m - 2^{i + 1}, 2^i]$。因此，找到最低的这样的位置即可。

直接做（对每个区间枚举 $m$ 然后枚举 $b$）就可以做到 $O(n\log^3V)$。但是这显然不能过（会不会有卡常大神？）。

:::info[补充]

假设固定了 $m, b$，那么可以 $O(1)$ 计算出 $g(m, b)$。只要记录一个 $S$ 表示所有出现 $\le 2$ 次的位置，那么 $a_m - (a_b \cap a_m \cap S)$ 就是 $g(m, b)$ 了。

:::

---

当 $r$ 增大时，最大的 $g(m, b)$ 显然不会变小。

刚才过程很难直接优化，是因为我们对 $m, b$ 的限制太多了。不妨放宽一点。考虑什么样的 $m, b$ 可能会贡献到答案。除去那些 $g(m, b) = a_m$ 的，剩下的 $(m, b)$ 一定共同独占了某一个二进制位。那么，这样的 $m, b$ 肯定只有 $O(\log V)$ 种，逐一枚举即可。这样复杂度就是 $O(n\log^2V)$。

还有一个小问题是如何判断有没有 $g(m, b) = a_m$。这也简单，只要在上面枚举过程中对每个 $m$ 记录一下有几个 $b$，这个数字不等于区间长度 $-1$ 当且仅当存在另一个 $b$ 满足 $g(m, b) = a_m$。

:::success[代码]
```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

#define MAXN 200005
#define MAXV 25
#define MAXM (1 << MAXV)
#define lb(x) ((x) & -(x))

using ll = long long;

int n;

int a[MAXN];

struct Item
{
    int p;
    ll v;
};

ll res = 0;

struct Buc
{
    int c, s[2];
} buc[MAXM];

void calc(int *a, int n)
{
    if (n <= 1)
    {
        return;
    }
    for (int i = 0; i < MAXV; i++)
    {
        buc[1 << i] = {0, {0, 0}};
        if ((a[1] >> i) & 1)
        {
            buc[1 << i] = {1, {1, 0}};
        }
    }
    int mx = a[1], mv = 0, S = (1 << MAXV) - 1;
    for (int i = 2; i <= n; i++)
    {
        for (int j = MAXV - 1; ~j; j--)
        {
            if ((a[i] >> j) & 1)
            {
                if (buc[1 << j].c < 2)
                {
                    buc[1 << j].s[buc[1 << j].c] = i;
                }
                else
                {
                    S &= ~(1 << j);
                }
                buc[1 << j].c++;
            }
        }
        for (int j = 1; j <= i; j++)
        {
            int cnt = 0;
            for (int T = S & a[j]; T; T -= lb(T))
            {
                int k = lb(T);
                if (buc[k].c == 2)
                {
                    int l = buc[k].s[0] == j ? buc[k].s[1] : buc[k].s[0];
                    mv = max(mv, a[j] - (a[l] & a[j] & S));
                    if ((k << 1) > (a[l] & a[j] & S))
                    {
                        cnt++;
                    }
                }
            }
            if (cnt < i - 1)
            {
                mv = max(mv, a[j]);
            }
        }
        mx = max(mx, a[i]);
        res += mv - mx;
    }
}

int main()
{
    cin >> n;
    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
    }
    ll su = 0;
    vector<Item> stk;
    stk.push_back(Item{0, 1 << 26});
    for (int i = 1; i <= n; i++)
    {
        int l = i;
        while (stk.back().v <= a[i])
        {
            su -= (l - stk.back().p) * stk.back().v;
            l = stk.back().p;
            stk.pop_back();
        }
        su += 1ll * (i - l + 1) * a[i];
        stk.push_back({l, a[i]});
        res += su;
    }
    for (int i = 1; i <= n; i++)
    {
        calc(a + i - 1, min(MAXV + 1, n - i + 1));
    }
    cout << res % 998244353 << '\n';
    return 0;
}
```

:::
