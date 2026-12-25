不久前从 [OI Wiki 那儿](https://oi-wiki.org/dp/opt/slope-trick/) 学的 Slope Trick，写发题解巩固一下。

首先，我们设 $f_{i, j}$ 为已考虑前 $i$ 个柱子，并且第 $i$ 个被调整至 $j$ 时的最小代价，那么容易得到朴素的转移：

$$f_{i, j} = \min_{k = j - H}^{j + H} f_{i - 1, k} + |j - S_i|$$

时间复杂度达到了惊人的 $O(nV^2)$，考虑优化。

我们注意到每次加进来绝对值函数 $w = |j - S_i|$，其图像是一段折线。

这提示我们使用 Slope Trick，考虑将 $f_{i, j}$ 改写成函数形式 $f_i(j)$，那么前面的 $\min$ 操作就是将曲折的地方“拍平”，通过手玩样例可以归纳发现，$y = f_i(x)$ 的图像永远是左边一段斜率递减的折线，中间一条水平线段，右边一段斜率递增的折线。

那么这个状态的转移就有了一个更为形象的表述：将图像左右两端拉开，中间加一折线段。

对应到 Slope Trick，就是：
1. 原负斜率段向左移动 $h$，正斜率段向右移动 $h$；
2. 插入两次 $a_i$。

考虑到所有操作都集中在平的那段，我们开个对顶堆来维护左右两部分的拐点，那么第一个操作打懒标记即可，第二个操作分别向两边插一个 $a_i$，然后需要维护一下对顶堆，因为未必最大堆的堆顶仍然小于等于最小堆的堆顶。

最后考虑如何统计答案，事实上，画图可以发现，每次交换堆顶时，函数会平移堆顶差的距离，累加即可。

最后献上极其丑陋的代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define endl '\n'
#define eb emplace_back
#define ep emplace
#define fi first
#define se second
#define rep(i, l, r, ...) for (int i = (l), i##e = (r), ##__VA_ARGS__; i <= i##e; ++i)
#define per(i, r, l, ...) for (int i = (r), i##e = (l), ##__VA_ARGS__; i >= i##e; --i)
#define mst(x, val) memset(x, val, sizeof(x))
#define mcp(from, to) memcpy(to, from, sizeof(to))
#define mid (((l) + (r)) >> 1)
#define int ll
typedef long long ll;
typedef vector<int> vi;
typedef pair<int, int> pii;
constexpr int MAXN = 2e5 + 10, inf = 1e18;
int n, h, x, lt, rt, ans;
priority_queue<int> pqmx;
priority_queue<int, vi, greater<>> pqmn;
signed main()
{
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin >> n >> h;
    while (n--)
    {
        cin >> x, lt += h, rt += h;                   // 区间平移打标记
        pqmx.emplace(x + lt), pqmn.emplace(x - rt);   // 插入两次 x
        int l = pqmx.top() - lt, r = pqmn.top() + rt; // 调整对顶堆
        while (l > r)
        {
            pqmn.pop(), pqmx.pop();
            ans += l - r; // 相当于函数平移了
            pqmx.emplace(r + lt), pqmn.emplace(l - rt);
            l = pqmx.top() - lt, r = pqmn.top() + rt;
        }
    }
    cout << ans;
    return 0;
}
```
