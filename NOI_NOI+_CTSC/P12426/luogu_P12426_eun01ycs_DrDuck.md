先找到从左往右第一个 $B$ 的位置 $l$ 和从右往左第一个 $B$ 的位置 $r$。具体来说，比如要求从左往右，只要 $M_{l,n}=M_{l+1,n}$ 我们就一直右移左指针 $l$，从右往左同理。

从左往右枚举 $i \in [l+1,r-1]$，分类讨论：

* 假如区间 $[l+1,i-1]$ 的众数和区间 $[i+1,r-1]$ 的众数都不是 $B$，则第 $i$ 个字母是 $B$ 当且仅当 $M_{l+1,i}$ 不等于 $M_{l+1,i-1}+1$ 且 $M_{i,r-1}$ 不等于 $M_{i+1,r-1}+1$，即第 $i$ 个字母既不是区间 $[l+1,i-1]$ 的众数也不是区间 $[i+1,r-1]$ 的众数，那么第 $i$ 个字母只能是 $B$。
* 假如区间 $[l+1,i-1]$ 的众数是 $B$，那么区间 $[l,i]$ 的众数也一定是 $B$，假如区间 $[l,i-1]$ 向右扩展一个能使众数多 $1$，则第 $i$ 个字母一定是 $B$。区间 $[i+1,r-1]$ 的众数是 $B$ 同理。

复杂度 $O(n^2)$，~~瓶颈在于读入~~。
# CODE
```cpp
#include<bits/stdc++.h>
#define int long long
#define void inline void
using namespace std;
const int maxn = 2048;
int n;
int a[maxn][maxn];
bool vis[maxn];
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    for (int i = 1; i <= n; i++)
    {
        for (int j = i; j <= n; j++)
        {
            cin >> a[i][j];
        }
    }
    int l = 1, r = n;
    while (a[l + 1][n] == a[l][n])
    {
        l++;
    }
    while (a[1][r - 1] == a[1][r])
    {
        r--;
    }
    vis[l] = vis[r] = 1;
    for (int i = l + 1; i <= r - 1; i++)
    {
        if (a[l + 1][i - 1] == a[l][i - 1] && a[i + 1][r - 1] == a[i + 1][r])
        {
            if ((a[l + 1][i] == a[l + 1][i - 1] + 1) || (a[i][r - 1] == a[i + 1][r - 1] + 1))
            {
                continue;
            }
            vis[i] = 1;
        }
        else if ((a[l][i - 1] == a[l + 1][i] && a[l][i] == a[l][i - 1] + 1) || (a[i + 1][r] == a[i][r - 1] && a[i][r] == a[i + 1][r] + 1))
        {
            vis[i] = 1;
        }
    }
    for (int i = 1; i <= n; i++)
    {
        if (vis[i])
        {
            cout << i << ' ';
        }
    }
    return 0;
}
```
