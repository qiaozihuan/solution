# 题目解析：

题目看起来很抽象，毕竟是要在一个平面内进行删线操作，所以，我们就要化二维为一维，如果我们将下面那条线翻转过来，我们就可以得到条件 $u > i$ 和 $v > j$，若我们将弦看成坐标的话，我们可以发现其实就是**每次选择一个点然后将右下角的点都去掉**，这样就是删除线段了。

所以，根据以上的分析，我们就可以得到两个优化方式，一个是若一条弦代表的点在其它的弦代表的点的右下角，则无法因这些点更新，直接无视不管。如果一个点的代价比他右上角的其中一个点的代价高，那么如果我们选那个点，就能得到更优的答案，因此，我们对 $a$ 数组和 $b$ 数组都取一个前缀最小值。

那么我们设 $dp_i$ 为删除 $i$ 条弦的最小代价，算的方式就是从 $i$ 到 $j$ 一一枚举 $dp_j$ 找出 $dp_j$ 和每个 $a_{x_j + 1} \times b_{y_i}$ 哪个最小，为了方便斜率优化，我们删掉求最小的函数，并将 $a_{x_j + 1} \times b_{y_i}$ 提出来与 $dp_j$ 相加，为了得到一次函数，我们将 $dp_j$ 移动到左边，并将 $dp_i$ 移动到右边那么，我们很容易就知道了 $a_{x_j + 1}$ 为导数 $k$ 至于 $dp_j$ 就是截距 $b$，然后都是单调的，可以用单调队列维护。

# 代码如下：

```

#include <bits/stdc++.h>
using namespace std;
#define int long long
struct node
{
    int x, y;
} dian[10000009];
int n, m, q[10000009];
double a[10000009], b[10000009], dp[10000009];
bool cmp(node x, node y)
{
    return (x.x == y.x) ? (x.y < y.y) : (x.x < y.x);
}
double work(int i, int j)
{
    if (dian[i + 1].x != dian[j + 1].x)
    {
        return (dp[i] - dp[j]) / (dian[j + 1].x - dian[i + 1].x);
    }
    return 0x3f3f3f3f3f3f3f;
}
signed main()
{
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
    }
    for (int i = n; i >= 1; i--)
    {
        cin >> b[i];
    }
    a[0] = b[0] = 0x3f3f3f3f3f3f3f;
    for (int i = 1; i <= n; i++)
    {
        a[i] = min(a[i], a[i - 1]);
        b[i] = min(b[i], b[i - 1]);
    }
    for (int i = 1; i <= m; i++)
    {
        cin >> dian[i].x >> dian[i].y;
    }
    for (int i = 1; i <= m; i++)
    {   
        dian[i].y = n + 1 - dian[i].y;
    }
    sort(dian + 1, dian + 1 + m, cmp);
    int p = 0;
    dian[0].y = 2147483647 / 3;
    for (int i = 1; i <= m; i++)
    {
        if (dian[i].y < dian[p].y)
        {
            dian[++p] = dian[i];
        }
    }
    m = p;
    int l = 1, r = 1;
    for (int i = 1; i <= m; i++)
    {
        dian[i].x = a[dian[i].x - 1], dian[i].y = b[dian[i].y - 1];
    }
    for (int i = 1; i <= m; i++)
    {
        while (l < r && work(q[l], q[l + 1]) <= dian[i].y)
        {
            l++;
        }
        int pos = q[l];
        dp[i] = dp[pos] + dian[pos + 1].x * dian[i].y;
        while (l < r && work(q[r - 1], q[r]) > work(q[r], i))
        {
            r--;
        }
        q[++r] = i;
    }
    cout << fixed << setprecision(0) << dp[m];
    return 0;
}

```
