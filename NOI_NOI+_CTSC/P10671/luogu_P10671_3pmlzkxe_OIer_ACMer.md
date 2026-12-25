[双倍经验](https://www.luogu.com.cn/problem/P5955)

# Solution
首先，我们可以把所有的向量想象成一种运动方案。

为方便统计，我们可以将运动方向选择后，连续选择符合条件的运动方案，毕竟根据向量性质，不同的加减方式，在选择的集合一定时，得到的结果一样。

由于我们要找距离源点最远的的运动结果，可以发现**只有在答案向量方向投影为正的向量**，才会对结果产生贡献，我们就要保证一开始的出发方案，与之后的每一次方案的夹角不会超过平角。

# Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
inline int read()
{
    register int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9')
    {
        if (ch == '-')
            f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
    {
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}
struct node
{
    int x, y;
    double jiao;
} xian[1000009];
int n;
const double pi = acos(-1.0);
signed main()
{
    n = read();
    for (int i = 1; i <= n; i++)
    {
        cin >> xian[i].x >> xian[i].y;
        if (!xian[i].x && !xian[i].y)
        {
            i--;
            n--;
            continue;
        }
        xian[i].jiao = atan2(xian[i].y, xian[i].x);
    }
    sort(xian + 1, xian + n + 1, [](node a, node b) { return a.jiao < b.jiao; });
    double dx = 0, dy = 0, ans = 0;
    for (int i = 1; i <= n; i++)
    {
        xian[i + n] = xian[i];
        xian[i + n].jiao += 2 * pi;
    }
    for (int l = 1, r = 1; l <= n; l++)
    {
        while (r < n + n && xian[r].jiao - xian[l].jiao < pi + 1e-10)
        {
            dx += xian[r].x;
            dy += xian[r].y;
            r++;
            ans = max(ans, dx * dx + dy * dy);
            // cout << "ans=" << ans << endl;
        }
        dx -= xian[l].x;
        dy -= xian[l].y;
        ans = max(ans, dx * dx + dy * dy);
    }
    // double res = sqrt(ans);
    cout << fixed << setprecision(3) << ans << endl;
    return 0;
}
```
