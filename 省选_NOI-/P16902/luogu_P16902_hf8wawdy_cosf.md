考虑在 $O($ 个数 $)$ 的复杂度内计算出所有前缀严格最小值。

显然 $a_1$ 是前缀最小值，那么第二个前缀最小值就在 $x = b_1 + 1$。那么第三个就在 $x + \frac{b_x}{x}$，依此类推。我们将它们倒序填入 $1, 2, \dots$ 即可。

这些数将原数组划分成了若干个完全独立的部分。每次递归都可以用 $(l, r, v)$ 来表示：当前区间为 $[l, r]$，最小值 $\ge v$。

直接做可以过掉排列的部分。对于有重复数的部分，显然它会成为一个内层 $(l, r, v)$ 的最后一个前缀最小值，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/7rhpy4ci.png)

此时只需要将 $v - 1$ 即可。

然后由于卡空需要用非递归 dfs。

```cpp
#include <iostream>
#include <vector>
using namespace std;

#define MAXN 5000006

using ll = long long;

int n;

ll a[MAXN];

struct Item
{
    int l, r, v;
} q[MAXN];
int ed = 0;

int main()
{
    cin >> n;
    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
    }
    q[ed = 1] = {1, n, 1};
    while (ed)
    {
        auto [l, r, v] = q[ed--];
        vector<int> cur;
        for (int i = l; i <= r; )
        {
            cur.push_back(i);
            if (ll(i - l + 1) * (r - i + 1) <= a[i])
            {
                break;
            }
            i += (a[i] / (i - l + 1));
        }
        int p = cur.back();
        if (ll(p - l + 1) * (r - p + 1) < a[p]) // 出现了相同的值
        {
            v--;
        }
        int las = r;
        while (!cur.empty())
        {
            p = cur.back();
            cur.pop_back();
            a[p] = v++;
            if (p < las)
            {
                q[++ed] = {p + 1, las, v};
            }
            las = p - 1;
        }
    }
    for (int i = 1; i <= n; i++)
    {
        cout << a[i] << ' ';
    }
    cout << '\n';
    return 0;
}

```
