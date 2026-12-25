场上第二个过的，但是离上一个有十分钟。

## 题意

给定长度为 $n$ 的字符串 $S$，$q$ 次询问，每次给定一个 $k$，求所有 $l + r = k$ 的子串 $S_{[l, r]}$ 的 border 数量之和。特别定义一个字符串本身是自己的 border。

要求 $O(n\log n + nq)$。

## 题解

考虑从 $S_{[l, r]}$ 递推到 $S_{[l - 1, r + 1]}$。

![](https://cdn.luogu.com.cn/upload/image_hosting/id9dt8i8.png)

如图，对于 $S_{[l - 1, r + 1]}$ 中任意一个长度 $\ge 3$ 的 border，将其前后各删掉一个字符之后，它就成为了 $S_{[l, r]}$ 的 border。因此，除了长度 $\le 2$ 的 $O(1)$ 个 border 以外，其他的所有 border 都会从上一个继承过来。

考虑提前贡献。我们发现这种有继承关系的 border 的 $l' + r'$ 也是一个定值，所以可以计算所有 $l' + r'$ 相等的 border 的出现次数。显然，这等于两个位置的最长公共前缀、后缀的较小值。

![](https://cdn.luogu.com.cn/upload/image_hosting/rxfdqqa7.png)

因此用 SA 维护即可。

实现时要把 ST 表小的那一维放到前面，这样对内存比较友好。否则可能会被卡常。

```cpp
#include <algorithm>
#include <iostream>
using namespace std;

#define MAXN 1000006
#define MAXL 21
#define MAXS (1 << 21)

using ll = long long;

int n, q;

int lg[MAXN];

struct SA
{
    int sa[MAXN], rk[MAXN << 1];
    int buc[MAXN], ork[MAXN << 1], id[MAXN];
    int hei[MAXN];

    int st[MAXL][MAXN];

    int n, m;

    inline void build(string s)
    {
        n = s.size();
        s = ' ' + s;
        fill(buc, buc + (m = 128) + 1, 0);
        for (int i = 1; i <= n; i++)
        {
            buc[rk[i] = s[i]]++;
        }
        for (int i = 1; i <= m; i++)
        {
            buc[i] += buc[i - 1];
        }
        for (int i = n; i; i--)
        {
            sa[buc[rk[i]]--] = i;
        }
        for (int w = 1; w < n; w <<= 1)
        {
            int j = 0;
            for (int i = n - w + 1; i <= n; i++)
            {
                id[++j] = i;
            }
            for (int i = 1; i <= n; i++)
            {
                if (sa[i] > w)
                {
                    id[++j] = sa[i] - w;
                }
            }
            fill(buc, buc + m + 1, 0);
            for (int i = 1; i <= n; i++)
            {
                buc[rk[i]]++;
            }
            for (int i = 1; i <= m; i++)
            {
                buc[i] += buc[i - 1];
            }
            for (int i = n; i; i--)
            {
                sa[buc[rk[id[i]]]--] = id[i];
            }
            m = 0;
            copy(rk + 1, rk + n + 1, ork + 1);
            for (int i = 1; i <= n; i++)
            {
                if (ork[sa[i]] == ork[sa[i - 1]] && ork[sa[i] + w] == ork[sa[i - 1] + w])
                {
                    rk[sa[i]] = m;
                }
                else
                {
                    rk[sa[i]] = ++m;
                }
            }
        }
        for (int i = 1; i <= n; i++)
        {
            hei[rk[i]] = max(0, hei[rk[i - 1]] - 1);
            if (rk[i] == 1)
            {
                continue;
            }
            while (i + hei[rk[i]] <= n && sa[rk[i] - 1] + hei[rk[i]] <= n && s[i + hei[rk[i]]] == s[sa[rk[i] - 1] + hei[rk[i]]])
            {
                hei[rk[i]]++;
            }
        }
        lg[0] = -1;
        for (int i = 1; i <= n; i++)
        {
            st[0][i] = hei[i];
            lg[i] = lg[i >> 1] + 1;
        }
        for (int l = 1; l <= lg[n]; l++)
        {
            for (int i = 1; i + (1 << l) - 1 <= n; i++)
            {
                st[l][i] = min(st[l - 1][i], st[l - 1][i + (1 << (l - 1))]);
            }
        }
    }

    inline int lcp(int u, int v)
    {
        if (u == v)
        {
            return n - u + 1;
        }
        u = rk[u], v = rk[v];
        if (u > v)
        {
            swap(u, v);
        }
        u++;
        int g = lg[v - u + 1];
        return min(st[g][u], st[g][v - (1 << g) + 1]);
    }
} pf, sf;

string s;

inline int lo(int l, int r)
{
    int ls = sf.lcp(l, r);
    int lp = pf.lcp(n - l + 1, n - r + 1);
    return min(ls, lp);
}

inline int le(int l, int r)
{
    int ls = sf.lcp(l + 1, r);
    int lp = pf.lcp(n - l + 1, n - r + 2);
    return min(ls, lp);
}

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> q;
    cin >> s;
    sf.build(s);
    pf.build(string(s.rbegin(), s.rend()));
    s = ' ' + s;
    while (q--)
    {
        int k;
        cin >> k;
        ll res = 1;
        int l = k >> 1, r = k - l;
        if (l != r && s[l] == s[r])
        {
            res += lo(l, r);
        }
        while (l > 1 && r < n)
        {
            res++; // 自己也是 border
            l--, r++;
            if (s[l] == s[r])
            {
                res += lo(l, r); // 按 border 长度奇偶性分类
            }
            if (s[l] == s[r - 1] && s[l + 1] == s[r])
            {
                res += le(l, r);
            }
        }
        cout << res << '\n';
    }
    return 0;
}
```
