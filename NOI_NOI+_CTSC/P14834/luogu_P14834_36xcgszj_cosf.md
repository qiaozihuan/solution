## 题意

定义一棵无限大的树，设其 bfs 序为 $1, 2, \dots$，则 $1$ 有 $1$ 个子节点，$2$ 有 $2$ 个子节点，$i$ 有 $i$ 个子节点。

我们只保留其中的前 $n$ 个点，然后给每个点赋一个初始 $=0$ 的值。要求支持 $q$ 次两种操作：

- 给定 $x, c$，将 $x$ 子树内所有点的值都二进制或上 $c$。
- 给定 $x$，求 $x$ 子树内所有点的值的二进制异或和。

$n \le 10^{18}$，$q \le 10^6$，$c \lt 2^{60}$。

## Part 1

经过打表可以发现，前 $n$ 个点的树高最多为 $9$。具体的，以下是每一层的编号最小的点的编号：

```text
1             // 1
2             // 2
3             // 3
5             // 4
12            // 5
68            // 6
2280          // 7
2598062       // 8
3374961778893 // 9
```

并且前 $7$ 层的点数只有 $2.6 \times 10^6$ 左右。

接下来的运算我们可能需要两个核心函数：

- 求点 $p$ 的父节点。对前 $7$ 层的节点进行预处理，后面的可以二分。
  
  具体的，设 $S_2(x) = \frac{x(x+1)}{2}$，则 $x$ 的直系儿子中编号最大的点编号为 $S_2(x) + 1$。依此就可以在 $O(\log n)$ 的复杂度内完成二分。
- 求点 $p$ 的子树大小（的奇偶性）。可以发现，这个子树在每一层都占据了连续的一段编号。因此，我们维护 $[l, r]$，转移到下一层即 $[l, r] \gets [S_2(l - 1) + 2, S_2(r) + 1]$。

  注意判断这个区间和 $[1, n]$ 的关系，并且注意运算过程中可能会爆 `long long`，需要使用 `__int128_t`。

## Part 2

考虑 $c = 1$ 怎么做。那么，对于一个点 $x$，如果其到根路径上有任意一个点被操作了，那么它此时的子树异或和就是子树大小的奇偶性。

否则，因为树高很小，我们可以尝试在操作 $x$ 的时候，更新对它的所有祖先的答案的影响。具体的，设 $s_x$ 表示子树的异或和，那么，在更新 $x$ 时，我们先求出原来的 $s_x$，然后再求出新的 $s'_x$（在这里就是子树大小奇偶性），那么我们要对 $x$ 到根上的所有 $s_i$ 都异或上 $s_x \oplus s'_x$。

注意一个 $s_x$ 在“$x$ 到根路径上有点操作过”的时候的值是无意义的。

可以发现这个过程可以做到 $O(\log n + h)$，其中 $h$ 为树高。

## Part 3

回到原题，如果直接拆位的话那复杂度会多一个 $\log V$，不太能过。

仍然用 Part 2 的做法。另设 $t_x$ 表示在 $x$ 应用过的所有 $c$ 的或和（不是异或和）。那么此时 $x$ 的子树和可以表述为：（不太会用 $\LaTeX$ 打这个东西）

```cpp
(s[x] & ~t[x]) | (t[x] * siz(x))
```

其实就是将操作过的位置忽略掉，然后再用子树大小把真正的值赋上。具体存的时候只会存直接应用的值 $t'_x$，要求定义的 $t_x$ 只需将到根路径上的所有 $t'_x$ 或起来即可。

对于一个 $c$，我们可以直接忽略那些已经操作过的位。那么，剩下的位处理就和 Part 2 一模一样了。此时的 $s_x \oplus s'_x$ 可以表示为：

```cpp
(query(x) & c) ^ (c * siz(x))
```

因此也可以做到 $O(\log n + h)$。

因为要存 $t, s$，实现过程可能需要用到 `umap`，反正没卡就过了。

```cpp
#include <unordered_map>
#include <iostream>
using namespace std;

#define MAXN 5000006

using ll = long long;

ll n;

int fa[MAXN];
ll dl[10] = {
    0,
    1, // 1
    2, // 2
    3, // 3
    5, // 4
    12, // 5
    68, // 6
    2280, // 7
    2598062, // 8
    3374961778893, // 9
};

ll qfa(ll p) // 获得父节点
{
    if (p < dl[8])
    {
        return fa[p];
    }
    int cd = p < dl[9] ? 7 : 8;
    ll l = dl[cd], r = dl[cd + 1] - 1;
    while (l < r)
    {
        ll mid = (l + r) >> 1;
        if ((__int128_t)mid * (mid + 1) / 2 >= p)
        {
            r = mid;
        }
        else
        {
            l = mid + 1;
        }
    }
    return l;
}

unordered_map<ll, int> mp;
int mid = (int)dl[8] - 1;
int id(ll p)
{
    if (p < dl[8])
    {
        return (int)p;
    }
    else if (!mp.count(p))
    {
        return mp[p] = ++mid;
    }
    return mp[p];
}

ll tag[MAXN], sum[MAXN];

bool siz(ll p) // 子树大小的奇偶性
{
    bool res = 1;
    __int128_t l = p, r = p;
    while (true)
    {
        l = l * (l - 1) / 2 + 2;
        r = r * (r + 1) / 2 + 1;
        if (r >= n)
        {
            if (l > n)
            {
                return res;
            }
            return res ^ ((n - l + 1) & 1);
        }
        res ^= (r - l + 1) & 1;
    }
    return 0;
}

ll query(ll p)
{
    ll res = sum[id(p)], ta = 0;
    for (ll q = p; q; q = qfa(q))
    {
        ta |= tag[id(q)];
    }
    return (res & ~ta) | (ta * siz(p));
}

void modi(ll p, ll c)
{
    ll ta = 0;
    for (ll q = p; q; q = qfa(q))
    {
        ta |= tag[id(q)];
    }
    c &= ~ta;
    ll nv = (c * siz(p)) ^ (query(p) & c);
    tag[id(p)] |= c;
    for (ll q = p; q; q = qfa(q))
    {
        sum[id(q)] ^= nv;
    }
}

int main()
{
    int q;
    cin >> n >> q;
    int cur = 1;
    for (int i = 1; i < dl[8]; i++)
    {
        bool end = false;
        for (int j = 1; j <= i; j++)
        {
            fa[++cur] = i;
            if (cur == dl[8] - 1)
            {
                end = true;
                break;
            }
        }
        if (end)
        {
            break;
        }
    }
    while (q--)
    {
        int o;
        ll x, c;
        cin >> o >> x;
        if (o == 1)
        {
            cin >> c;
            modi(x, c);
        }
        else
        {
            cout << query(x) << '\n';
        }
    }
    return 0;
}

```
