# P11775 [COTS 2013] 集合合并 / RAZGOVORI の题解

这个做法的证明难度直接黑，21:28 做完了 22:25 才口胡证明完。

## 题意

有 $n$ 个集合 $s_i$，以及初始时 $s_i=\{i\}$。

每天你可以选出若干个集合两两配对，每一对的两个集合更新为它们的并集。

注意每个题解每天只能被操作一次，要求构造最小天数方案。

## 分析

### $10pts$

我也不知道是不是这一档。

观察到 $n=2^k$ 时是简单的。

直接每次间隔 $1,2,\dots,2^{n-1}$ 配对就行了。

:::info[Code]
乱写的，只能过 $n=2^k$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#define int ll

const int N = 1e6 + 10;
const int INF = 1e18;
const int MOD = 998244353;
using it2 = array<int, 2>;

signed main()
{
    cin.tie(0)->sync_with_stdio(false), cout.setf(ios::fixed), cout.precision(10);

    int n;
    cin >> n;
    for (int d = 1; d < n; d += d)
    {
        cout << "jutro\n";
        for (int r = 0; r < d; ++r)
        {
            for (int k = 0; (k + 1) * d + r < n; k += 2)
            {
                cout << k * d + r + 1 << ' ' << (k + 1) * d + r + 1 << '\n';
            }
        }
    }
    cout << "kraj\n";

    return 0;
}
```
:::

### $85pts$

如果 $n\not=2^k$，则求出最大的 $m=2^k<n$。

最开始把 $s_{m+1},s_{m+2},\dots,s_{n}$ 与 $s_1,s_2,\dots,s_{n-m}$ 配对，这样再做前面的 $m=2^k$ 后 $s_1,s_2,\dots,s_m$ 都等于 $\{1,2,\dots,n\}$，最后再和 $s_{m+1},s_{m+2},\dots,s_{n}$ 匹配即可。

:::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#define int ll

const int N = 1 << 10;
const int INF = 1e18;
const int MOD = 998244353;
using it2 = array<int, 2>;

signed main()
{
    cin.tie(0)->sync_with_stdio(false), cout.setf(ios::fixed), cout.precision(10);

    int n;
    cin >> n;
    int m = 1 << __lg(n);
    if (m != n)
    {
        cout << "jutro\n";
        for (int i = 1; i <= n - m; ++i)
        {
            cout << i << ' ' << i + m << '\n';
        }
    }
    for (int d = 1; d < m; d += d)
    {
        cout << "jutro\n";
        for (int r = 0; r < d; ++r)
        {
            for (int k = 0; (k + 1) * d + r < m; k += 2)
            {
                cout << k * d + r + 1 << ' ' << (k + 1) * d + r + 1 << '\n';
            }
        }
    }
    if (m != n)
    {
        int m = 1 << __lg(n);
        cout << "jutro\n";
        for (int i = 1; i <= n - m; ++i)
        {
            cout << i << ' ' << i + m << '\n';
        }
    }
    cout << "kraj\n";

    return 0;
}
```
:::

### $100pts$

我们看看哪些点挂了，我们把上面那份代码改为 `return n % 2;`。

观察 [$85pts$](https://www.luogu.com.cn/record/244029886) 和 [修改后](https://www.luogu.com.cn/record/244031057) 的一对比，发现奇数的情况全过了。

所以大胆猜测奇数做法没问题。

这个证明好难啊，猜的结论无法简单证明，有人搞出来了艾特我一下。

:::info[口胡的~~错误~~感性证明]
不管 $n=1$。

每个集合每天大小最多翻倍，所以说 $day\ge\lceil\log_2n\rceil$，我们尝试证明 $n$ 是奇数时 $day=\lceil\log_2n\rceil$ 是不可行的。

先证明 $n$ 是奇数时所用天数是单调不降的，这个~~显然~~**是我猜的**。

所以我们只用证明 $n=2^k+1$ 时需要 $k+2$ 次即可。

因为 $m=2^k$ 时我们每天都操作 $m/2$ 组，不可能再额外插一个集合了。

所以 $n$ 至少和其他集合合并一次，否则其他数就合不出全集。接下来 $k$ 次不管怎么操作至少不包含一个集合，就有 $\ge1$ 个集合不是全集，因此一定要再来一次操作才能结束。
:::

所以考虑偶数怎么做。

偶数我们可以简单倍增，具体的，直接每次间隔 $1,3,\dots$ 配对就行了，注意要看成一个循环数组才可以刚好匹配完。

简单拼包即可。

:::info[再口胡一个证明]
设 $a_{n+1}=a_1,a_{n+2}=a_2,\cdots$。

我们有结论：第 $k$ 次操作后都有 $\forall i\bmod2=1,s_i=\{i,i+1,\dots,i+2^k-1\}$。

结论证明是简单的，根据结论可得所需天数为 $\lceil\log_2n\rceil$，为下界。
:::

:::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#define int ll

const int N = 1 << 10;
const int INF = 1e18;
const int MOD = 998244353;
using it2 = array<int, 2>;

signed main()
{
    cin.tie(0)->sync_with_stdio(false), cout.setf(ios::fixed), cout.precision(10);

    int n;
    cin >> n;
    if (n % 2 == 0)
    {
        for (int d = 2; d / 2 < n; d += d)
        {
            cout << "jutro\n";
            for (int i = 1; i <= n; i += 2)
            {
                int j = (i + d - 1) % n == 0 ? n : (i + d - 1) % n;
                cout << i << ' ' << j << '\n';
            }
        }
        cout << "kraj\n";
        return 0;
    }
    int m = 1 << __lg(n);
    if (m != n)
    {
        cout << "jutro\n";
        for (int i = 1; i <= n - m; ++i)
        {
            cout << i << ' ' << i + m << '\n';
        }
    }
    for (int d = 1; d < m; d += d)
    {
        cout << "jutro\n";
        for (int r = 0; r < d; ++r)
        {
            for (int k = 0; (k + 1) * d + r < m; k += 2)
            {
                cout << k * d + r + 1 << ' ' << (k + 1) * d + r + 1 << '\n';
            }
        }
    }
    if (m != n)
    {
        int m = 1 << __lg(n);
        cout << "jutro\n";
        for (int i = 1; i <= n - m; ++i)
        {
            cout << i << ' ' << i + m << '\n';
        }
    }
    cout << "kraj\n";

    return 0;
}
```
:::
