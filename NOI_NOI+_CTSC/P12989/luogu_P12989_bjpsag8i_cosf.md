做法可以拓展至任意 $n=2^k$。可以证明若 $n \ne 2^k$ 则交互库一定存在方法使得最终的数字一定不全 $0$。

$n = 1$ 显然是容易的，直接输出 `1` 即可。$n = 2$ 的时候，我们先尝试 `11`。如果不可以，说明两位不同。此时接着 `01, 11` 就行了。

$n = 4$ 时，因为我们可以用 `1111` 来强制翻转所有位置（且代价较小），所以本质不同的局面只有四种：

```
0000, 0001, 0011, 0101
```

对于第四种，直接 `0101` 就可以变成第一种。对于中间两种，我们可以通过 `0011, 0001` 来达成之间的转化：

![](https://cdn.luogu.com.cn/upload/image_hosting/58rtvy7k.webp)

于是我们只需要在 `0011, 0001, 0011` 之间均插入 `1111, 0101, 1111` 就可以达成目标。

观察 $n = 1, 2, 4$ 的策略：

```
- n = 1:
  1
- n = 2:
  11 01 11
- n = 4:
       1111 0101 1111
  0011 1111 0101 1111
  0001 1111 0101 1111
  0011 1111 0101 1111
```

非常有规律。设 $n = 2^k$ 的操作序列为 $A_k$（长度为 $2^n - 1$），定义序列 $A'_k$ 满足 $A'_{k, i} = \overline{A_{k, i} A_{k, i}}$，例如 `01` 变成 `0101`。则 $n = 2^{k + 1}$ 可以构造 $A_{k + 1} = A'_k A_{k, 1} A'_kA_{k, 2} A'_k A_{k, 3} \dots A_{k, 2^{2^k} - 1}A'_k$，长度为 $2^{2^{k+1}}-1$。

在 $n=8$ 只用操作 $255$ 次，可以通过。

---

这东西到底有啥原理呢？

我们可以将原序列从中间劈开成为两半，称为 $L, R$。我们目标是让 $L, R$ 分别变成 $0$。这等价于先让 $L \oplus R$ 全 $0$，再让 $L$ 变成 $0$。

对序列的连续 $\frac n2$ 个位置异或上一个数，就相当于让 $L \oplus R$ 异或上一个数的循环位移。因此我们直接采取 $A_k$ 就可以在某次让 $n = 2^{k +1}$ 的 $L = R$。

现在 $L = R$，那就直接变成了 $n/2$ 的子问题，将 $A_k$ 每个数复制一遍变成 $A'_k$ 就行了。

:::success[[Code](https://www.luogu.com.cn/record/298754105)]{open}

```cpp

#include <algorithm>
#include <iostream>
using namespace std;

namespace USER
{
    using bsi = basic_string<int>;

    bsi ops;

    bsi calc(int p)
    {
        if (p == 1)
        {
            return {1};
        }
        bsi las = calc(p >> 1);
        bsi cur;
        for (int v : las)
        {
            cur.push_back(v | (v << (p >> 1)));
        }
        for (int v : las)
        {
            cur.push_back(v);
            for (int v : las)
            {
                cur.push_back(v | (v << (p >> 1)));
            }
        }
        return cur;
    }
}

void init(int n)
{
    using namespace USER;
    ops = calc(n);
}

int solve()
{
    using namespace USER;
    int res = ops.back();
    ops.pop_back();
    return res;
}

// --- ADAPTER ---

int main()
{
    int t;
    cin >> t;
    while (t--)
    {
        init(8);
        for (; ; )
        {
            int b = solve();
            for (int i = 0; i < 8; i++)
            {
                cout << (b & 1);
                b >>= 1;
            }
            cout << endl;
            int x;
            cin >> x;
            if (x == 0)
            {
                break;
            }
        }
    }
    return 0;
}

```

:::
