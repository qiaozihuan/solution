本题难点在于发现随便想的做法复杂度正确。

显然答案具有单调性，随着数的增多答案只会变小。

先考虑最高位 $2^i$，一定是有一段前缀是 $1$，一段后缀是 $0$。于是可以直接从前往后扫，若某一个数 $m$ 之前，所有 $2^i$ 位为 $0$ 的数超过了 $C$，那么 $[m, n]$ 答案的 $2^i$ 位是 $0$，$[1, m)$ 是 $1$。

然后考虑递归地做这个问题。每次递归都可以用 $(l, r, i, \mathit{buc}_S)$ 表示，其中 $[l, r]$ 表示当前递归的区间，已经决策了 $2^{i + 1}, \dots, 2^{k - 1}$（当前在决策 $2^i$），并且前 $l - 1$ 个数中，高位合法的数在低 $i$ 位中的总和为 $\mathit{buc}_S$，即：
$$
buc_{w_j \cap [i - 1]} \gets c_j, w_j\text{ 高位合法}
$$
那么我们先将 $\mathit{buc}_S$ 中最高位为 $0$ 的数加起来，再从 $l$ 往 $r$ 扫。

在递归到左半部分的时候，我们要将 $\mathit{buc}_{S \cup \{i\}}$ 加到 $\mathit{buc}_S$ 上。

分析一下复杂度，一共递归 $k$ 层，那么每个数被扫到的次数为 $k$，这部分复杂度 $O(nk)$。

其次，合并桶的复杂度为 $T(2^k) = 2T(2^{k - 1}) + O(2^k) = O(2^kk)$。

总复杂度 $O((n + 2^k)k)$。

:::success[[Code](https://www.luogu.com.cn/record/283710387)]{open}

```cpp
#include <iostream>
using namespace std;

#define MAXN 2000006
#define MAXK 22
#define MAXS 4300006

using ll = long long;

int n, K;
ll C;

ll w[MAXN], c[MAXN];

ll buc[MAXS];

ll res[MAXN];

void dfs(int l, int r, int k, int pre)
{
    if (l > r)
    {
        return;
    }
    if (!k)
    {
        for (int i = l; i <= r; i++)
        {
            res[i] = pre;
        }
        return;
    }
    ll su = 0;
    for (int i = 0; i < (1 << (k - 1)); i++)
    {
        su += buc[i];
    }
    for (int i = l; i <= r; i++)
    {
        if (((pre >> k) & (w[i] >> k)) == (w[i] >> k))
        {
            buc[w[i] & ((1 << k) - 1)] += c[i];
        }
        if (((pre >> k) & (w[i] >> k)) == (w[i] >> k) && ((~w[i] >> (k - 1)) & 1))
        {
            su += c[i];
        }
        if (su >= C)
        {
            if (((pre >> k) & (w[i] >> k)) == (w[i] >> k))
            {
                buc[w[i] & ((1 << k) - 1)] -= c[i];
            }
            dfs(i, r, k - 1, pre);
            for (int j = l; j < i; j++)
            {
                if (((pre >> k) & (w[j] >> k)) == (w[j] >> k))
                {
                    buc[w[j] & ((1 << k) - 1)] -= c[j];
                }
            }
            for (int j = 0; j < (1 << (k - 1)); j++)
            {
                buc[j] += buc[j + (1 << (k - 1))];
            }
            dfs(l, i - 1, k - 1, pre | (1 << (k - 1)));
            for (int j = 0; j < (1 << (k - 1)); j++)
            {
                buc[j] -= buc[j + (1 << (k - 1))];
            }
            return;
        }
    }
    for (int i = l; i <= r; i++)
    {
        if (((pre >> k) & (w[i] >> k)) == (w[i] >> k))
        {
            buc[w[i] & ((1 << k) - 1)] -= c[i];
        }
    }
    for (int j = 0; j < (1 << (k - 1)); j++)
    {
        buc[j] += buc[j + (1 << (k - 1))];
    }
    dfs(l, r, k - 1, pre | (1 << (k - 1)));
    for (int j = 0; j < (1 << (k - 1)); j++)
    {
        buc[j] -= buc[j + (1 << (k - 1))];
    }
}

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> K >> C;
    int mi = n + 1;
    ll su = 0;
    for (int i = 1; i <= n; i++)
    {
        cin >> w[i] >> c[i];
        res[i] = -1;
        su += c[i];
        if (su >= C && mi > n)
        {
            mi = i;
        }
    }
    for (int i = 1; i < mi; i++)
    {
        buc[w[i]] += c[i];
    }
    dfs(mi, n, K, 0);
    for (int i = 1; i <= n; i++)
    {
        cout << res[i] << '\n';
    }
    return 0;
}
```



:::
