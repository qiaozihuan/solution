#### 题意

你在一个 $n × m$ 大小的房间里拼贴瓷砖，瓷砖的大小是 $1 × 2$，当若干个**整块**瓷砖拼在一起时长为高的两倍，这若干个瓷砖便视作一整块。

求最少的瓷砖数和最多的瓷砖数。

#### 思路

正着做不好做，考虑倒着删除瓷砖。

先考虑瓷砖最少的情况：

- 如果 $n$ 为偶数，可以递归 $n, m - n / 2$。
- 如果 $m > 2n$，可以递归 $n, m - 2 × n$。
- 如果 $m < 2n$，且 $m$ 为偶数，可以递归 $n - m / 2, m$。

再考虑瓷砖最多的情况，跟上面的差不多：

- 如果 $n$ 为偶数，可以直接删除 $n, m - n / 2$。
- 如果 $m > 2n$，可以直接删除 $n, m - 2 × n$。
- 如果 $m < 2n$，且 $m$ 为偶数，可以直接删除 $n - m / 2, m$。

直接记忆化搜索。

然后发现直接这么做空间是会爆炸的，发现对于 $4n < m$ 时，没必要进行那么多删除操作，直接一次性删完就可以了。

#### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n, m;
map<pair<int, int>, int> mpmin, mpmax;
int dfsmin(int n, int m)
{
    if (n > m)
    {
        swap(n, m);
    }
    if (mpmin[{n, m}])
    {
        return mpmin[{n, m}];
    }
    if (m > 4 * n)
    {
        int val = (m - 1) / (2 * n);
        if (m - val * 2 * n <= 2 * n)
        {
            val--;
        }
        int x = dfsmin(n, m - 2 * n * val);
        return mpmin[{n, m}] = x + val;
    }
    else if (m > 2 * n)
    {
        int x = dfsmin(n, m - 2 * n);
        if (n % 2 == 0)
        {
            int y = dfsmin(n, m - n / 2);
            x = min(x, y);
        }
        return mpmin[{n, m}] = x + 1;
    }
    else if (m == 2 * n)
    {
        if (n % 2 == 1)
        {
            return 1;
        }
        return mpmin[{n, m}] = 1;
    }
    else
    {
        int x = 1e18, y = 1e18;
        if (n % 2 == 0)
        {
            x = dfsmin(n, m - n / 2);
        }
        if (m % 2 == 0)
        {
            y = dfsmin(n - m / 2, m);
        }
        return mpmin[{n, m}] = min(x, y) + 1;
    }
}
int dfsmax(int n, int m)
{
    if (n > m)
    {
        swap(n, m);
    }
    if (mpmax[{n, m}])
    {
        return mpmax[{n, m}];
    }
    if (m > 4 * n)
    {
        int val = (m - 1) / (2 * n) - (m - (m - 1) / (2 * n) * 2 * n <= 2 * n);

        int x = dfsmax(n, m - 2 * n * val);
        if (n % 2 == 0)
        {
            return mpmax[{n, m}] = x + 4 * val;
        }
        else
        {
            return mpmax[{n, m}] = x + val;
        }
    }
    else if (m > 2 * n)
    {
        int x = dfsmax(n, m - 2 * n);
        if (n % 2 == 0)
        {
            int y = dfsmax(n, m - n / 2);
            x = max(x, y);
        }
        return mpmax[{n, m}] = x + 1;
    }
    else if (m == 2 * n)
    {
        if (n % 2 == 0)
        {
            return mpmax[{n, m}] = 1 + dfsmax(n, m - n / 2);
        }
        return n % 2;
    }
    else
    {
        int x = -1e18, y = -1e18;
        if (n % 2 == 0)
        {
            x = dfsmax(n, m - n / 2);
        }
        if (m % 2 == 0)
        {
            y = dfsmax(n - m / 2, m);
        }
        return mpmax[{n, m}] = max(x, y) + 1;
    }
}
signed main()
{
    cin >> n >> m;
    cout << dfsmin(n, m) << " " << dfsmax(n, m) << endl;
}
```
