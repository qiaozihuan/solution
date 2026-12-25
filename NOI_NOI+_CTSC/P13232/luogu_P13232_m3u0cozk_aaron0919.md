### [P13232 [GCJ 2015 #3] River Flow - 洛谷](https://www.luogu.com.cn/problem/P13232)

首先读题很困难，题目大意就是初始有一个全为未知数的无限长数组 $A^{0}$，然后你要判断是否可以通过若干次操作修改得到给定的 $A$。每次操作形如选择长度 $L\in\{1,2,\dots,D\}$ 和起始点 $S$，对于所有这些区间 $[S,S+L),[S+2L,S+3L),\dots$ 进行区间加一。如果可以，求出最小操作次数。

转换后的题目大意依旧非常抽象，现在让我们来观察。

首先若 $\exist i,A_i\not=A_{i+2D}$ 就无解。这个是显然的，毕竟最长一个周期长为 $2D$，如果有解就可以截取 $A$。

由于初始时整个数组数全部相同，这启示我们差分，对于差分后的数组接着观察。

因为所有的 $L$ 都是二的幂，如果 $L_1<L_2$ 那么 $L_1$ 对周期为 $L_2$ 的操作后的差分数组是没有影响的，这也比较显然。

于是我们可以从大到小枚举 $L$，每层分别撤销修改，撤销修改是简单的。

注意撤销操作不能把 $A$ 扣成负的，差分也应该做环上差分，可能难度都在读题上了。

:::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#define int ll

void solve()
{
    int n, d;
    cin >> n >> d;
    vector<int> a(n);
    for (int i = 0; i < n; ++i)
    {
        cin >> a[i];
    }
    for (int i = 2 * d; i < n; ++i)
    {
        if (a[i] != a[i - 2 * d])
        {
            cout << "CHEATERS!\n";
            return;
        }
    }
    a.resize(2 * d);
    vector<int> b(2 * d);
    b[0] = a[0] - a.back();
    for (int i = 1; i < 2 * d; ++i)
    {
        b[i] = a[i] - a[i - 1];
    }
    int res = 0;
    while (d)
    {
        for (int i = 0; i < d; ++i)
        {
            if ((b[i] + b[i + d]) % 2)
            {
                cout << "CHEATERS!\n";
                return;
            }
            if (b[i] > b[i + d])
            {
                int cnt = (b[i] - b[i + d]) / 2;
                res += cnt;
                for (int j = i; j < i + d; ++j)
                {
                    a[j] -= cnt;
                    if (a[j] < 0)
                    {
                        cout << "CHEATERS!\n";
                        return;
                    }
                }
            }
            else if (b[i] < b[i + d])
            {
                int cnt = (b[i + d] - b[i]) / 2;
                res += cnt;
                for (int j = 0; j < i; ++j)
                {
                    a[j] -= cnt;
                    if (a[j] < 0)
                    {
                        cout << "CHEATERS!\n";
                        return;
                    }
                }
                for (int j = i + d; j < 2 * d; ++j)
                {
                    a[j] -= cnt;
                    if (a[j] < 0)
                    {
                        cout << "CHEATERS!\n";
                        return;
                    }
                }
            }
            b[i] = (b[i] + b[i + d]) / 2;
        }
        d /= 2;
    }
    cout << res << '\n';
}

signed main()
{
    cin.tie(0)->sync_with_stdio(false), cout.setf(ios::fixed), cout.precision(10);

    int T;
    cin >> T;
    for (int RP = 1; RP <= T; ++RP)
    {
        cout << "Case #" << RP << ": ";
        solve();
    }

    return 0;
}
```
:::
