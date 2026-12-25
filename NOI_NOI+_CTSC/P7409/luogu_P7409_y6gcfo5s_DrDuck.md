**前置芝士：后缀数组、单调栈**

如果直接枚举所有后缀暴力统计复杂度是 $O(n^2)$ 的，显然不足以通过此题。考虑对其进行优化。

先将所有询问去重后按其对应后缀的字典序排名升序排序，求出排序后第 $i$ 个后缀和第 $i - 1$ 个后缀的 LCP 记为 $h_i$，则排序后第 $i$ 个后缀和第 $j$ 个后缀的 LCP 为 $\min_{k = i + 1}^j h_k$。可见对 LCP 起决定性因素的是那个最小的 $h_k$。这也给了我们一个思路：既然直接枚举会超时的话，不妨换个角度进行考虑，考虑每一个后缀的 $h$ 对答案的贡献有多大。

问题转化为求一个极长的区间 $[l, r]$，使 $h_k$ 在这个区间内起决定性因素，也就是说，在这个区间里，所有后缀的 $h$ 都比 $h_k$ 小，且 $l \le k$，$r \ge k$。然后这个问题就转化为了 [P2866](https://www.luogu.com.cn/problem/P2866)，可以使用单调栈解决。不会单调栈可以先去把 [P2866](https://www.luogu.com.cn/problem/P2866) 或者[模板题](https://www.luogu.com.cn/problem/P5788)过了。求出区间 $[l, r]$ 后，这个后缀对答案的贡献即为 $h_k \times (r - k + 1) \times (k - l + 1)$。注意我代码里的 $[l, r]$ 是开区间，所以写法和这里略有不同。

时间复杂度 $O(n \log n)$，瓶颈在于后缀数组，~~当然要是你用的是 DC3 当我没说~~。
# CODE
```cpp
#include<bits/stdc++.h>
#define int long long
#define void inline void
using namespace std;
const int maxn = 5e+5 + 5, mod = 23333333333333333;
int n, T, stot;
char s[maxn];
int x[maxn], y[maxn], sa[maxn], rk[maxn], c[maxn], h[maxn], st[maxn][22], lg2[maxn], lcp[maxn], a[maxn], stk[maxn], L[maxn], R[maxn];
void SA()
{
    int m = 'z';
    for (int i = 1; i <= n; i++)
    {
        x[i] = s[i];
        c[x[i]]++;
    }
    for (int i = 2; i <= m; i++)
    {
        c[i] += c[i - 1];
    }
    for (int i = n; i; i--)
    {
        sa[c[x[i]]--] = i;
    }
    for (int k = 1; k <= n; k <<= 1)
    {
        int ytot = 0;
        for (int i = n - k + 1; i <= n; i++)
        {
            y[++ytot] = i;
        }
        for (int i = 1; i <= n; i++)
        {
            if (sa[i] > k)
            {
                y[++ytot] = sa[i] - k;
            }
        }
        for (int i = 1; i <= m; i++)
        {
            c[i] = 0;
        }
        for (int i = 1; i <= n; i++)
        {
            c[x[i]]++;
        }
        for (int i = 2; i <= m; i++)
        {
            c[i] += c[i - 1];
        }
        for (int i = n; i; i--)
        {
            sa[c[x[y[i]]]--] = y[i];
        }
        swap(x, y);
        x[sa[1]] = 1;
        m = 1;
        for (int i = 2; i <= n; i++)
        {
            if (y[sa[i]] == y[sa[i - 1]] && y[sa[i] + k] == y[sa[i - 1] + k])
            {
                x[sa[i]] = m;
            }
            else
            {
                x[sa[i]] = ++m;
            }
        }
        if (n == m)
        {
            break;
        }
    }
    for (int i = 1; i <= n; i++)
    {
        rk[sa[i]] = i;
    }
    int k = 0;
    for (int i = 1; i <= n; i++)
    {
        if (rk[i] == 1)
        {
            continue;
        }
        if (k)
        {
            k--;
        }
        int j = sa[rk[i] - 1];
        while (i + k <= n && j + k <= n && s[i + k] == s[j + k])
        {
            k++;
        }
        h[rk[i]] = k;
    }
    for (int i = 1; i <= n; i++)
    {
        st[i][0] = h[i];
    }
    for (int i = 2; i <= n; i++)
    {
        lg2[i] = lg2[i / 2] + 1;
    }
    for (int j = 1; (1ll << j) <= n; j++)
    {
        for (int i = 1; i + (1ll << j) - 1 <= n; i++)
        {
            st[i][j] = min(st[i][j - 1], st[i + (1ll << (j - 1))][j - 1]);
        }
    }
}
inline int query(int l, int r)
{
    l = rk[l] + 1, r = rk[r];
    int d = lg2[r - l + 1];
    return min(st[l][d], st[r - (1ll << d) + 1][d]);
}
inline bool cmp(int x, int y)
{
    return rk[x] < rk[y];
}
void GOGOGO()
{
    int m;
    cin >> m;
    for (int i = 1; i <= m; i++)
    {
        cin >> a[i];
    }
    sort(a + 1, a + m + 1);
    m = unique(a + 1, a + m + 1) - a - 1;
    sort(a + 1, a + m + 1, cmp);
    for (int i = 2; i <= m; i++)
    {
        lcp[i] = query(a[i - 1], a[i]);
    }
    int ans = 0;
    stk[++stot] = 1;
    for (int i = 2; i <= m; i++)
    {
        while (stot && lcp[stk[stot]] > lcp[i])
        {
            R[stk[stot--]] = i;
        }
        L[i] = stk[stot];
        stk[++stot] = i;
    }
    while (stot)
    {
        R[stk[stot--]] = m + 1;
    }
    for (int i = 2; i <= m; i++)
    {
        ans = (ans + lcp[i] * (R[i] - i) * (i - L[i]) % mod) % mod;
    }
    cout << ans << '\n';
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> T;
    for (int i = 1; i <= n; i++)
    {
        cin >> s[i];
    }
    SA();
    while (T--)
    {
        GOGOGO();
    }
    return 0;
} 
```
