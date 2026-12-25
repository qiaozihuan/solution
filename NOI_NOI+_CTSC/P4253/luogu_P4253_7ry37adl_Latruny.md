## 前言

这题的 DP 太奇妙了，必须记录一下喵。

## Solution

一般的，我们从上往下遍历，只需枚举在该子树是从哪个叶子节点转移过来的即可。当这样做由于 $n$ 的范围较大，时间复杂度无法通过此题。

那么我们不妨由 **转移点推向被转移点**，即 **从下往上** 遍历。

该树为完全二叉树，故可以设 $f_{i, j, 0/1}$ 表示完成 $i$ 子树内的电灯且转移至 $i$ 的第 $j$ 级祖先（0）或第 $j$ 级祖先的另一个儿子（1）所花的最小代价。

这里设

* $fa(i, j)$ 表示 $i$ 的第 $j$ 级祖先
* $nxt(i, j)$ 表示 $i$ 的第 $j$ 级祖先的另一个儿子
* $dis(i, j)$ 为 $i$ 到第 $j$ 级祖先的距离
* $ls$ 为 $i$ 的左儿子，$rs$ 为 $i$ 的右儿子

一共有三种情况：

* 当 $i$ 为叶子节点时
  
  $$f_{i, j, 0} = dis(i, j) \times a_{fa(i, j)}$$
  $$f_{i, j, 1} = (dis(i, j) + dis(nxt(i, j), 1)) \times a_{nxt(i, j)}$$

* 当 $i$ 有左儿子无右儿子时
  
  $$f_{i, j, 0} = f_{ls, j + 1, 0} + dis(ls, 1) \times a_{ls}$$
  $$f_{i, j, 1} = f_{ls, j + 1, 1} + dis(ls, 1) \times a_{ls}$$

* 当 $i$ 有左儿子与右儿子时（先走左儿子与先走右儿子取最小）
  
  $$f_{i, j, 0} = \min(f_{ls, 1, 1} + f_{rs, j + 1, 0} + dis(ls, 1) \times a_{ls}, f_{rs, 1, 1} + f_{ls, j + 1, 0} + dis(rs, 1) \times a_{rs})$$
  $$f_{i, j, 1} = \min(f_{ls, 1, 1} + f_{rs, j + 1, 1} + dis(ls, 1) \times a_{ls}, f_{rs, 1, 1} + f_{ls, j + 1, 1} + dis(rs, 1) \times a_{rs})$$

以上结论均可由画图易得，这里不再赘述。

初始化为最大即可。（注意不能太小）

最后答案统计我们枚举每个节点，由节点往上将整棵树依次点亮的最小代价相加，最后对其代价取最小即可。

时间复杂度 $\mathcal{O}(n \log n)$。

## Code

代码喵。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

constexpr int N = 2e5 + 5;
int n, a[N], dis[N][20], f[N][20][2]; 

int fa(int id, int x) { return ((1 << x - 1) <= id ? id >> x : -1); }
int nxt(int id, int x) { return (id >> (x - 1)) ^ 1; }

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);

    cin >> n;
    for(int i = 1; i <= n; ++i) cin >> a[i];
    for(int i = 2; i <= n; ++i) {
        cin >> dis[i][1];
        for(int j = 2; ~fa(i, j); ++j)
            dis[i][j] = dis[fa(i, 1)][j - 1] + dis[i][1];
    } 

    for(int i = n; i; --i) 
        for(int j = 1; ~fa(i, j); ++j) {
            f[i][j][0] = f[i][j][1] = 0x3f3f3f3f3f3f3f3f;
            if((i << 1) > n) {
                f[i][j][0] = dis[i][j] * a[fa(i, j)];
                f[i][j][1] = (dis[i][j] + dis[nxt(i, j)][1]) * a[nxt(i, j)];
            }
            else if((i << 1 | 1) > n) {
                f[i][j][0] = f[i << 1][j + 1][0] + dis[i << 1][1] * a[i << 1];
                f[i][j][1] = f[i << 1][j + 1][1] + dis[i << 1][1] * a[i << 1];
            }
            else {
                f[i][j][0] = min(f[i][j][0], min(f[i << 1][1][1] + f[i << 1 | 1][j + 1][0] + dis[i << 1][1] * a[i << 1],
                                                 f[i << 1 | 1][1][1] + f[i << 1][j + 1][0] + dis[i << 1 | 1][1] * a[i << 1 | 1]));
                f[i][j][1] = min(f[i][j][1], min(f[i << 1][1][1] + f[i << 1 | 1][j + 1][1] + dis[i << 1][1] * a[i << 1],
                                                 f[i << 1 | 1][1][1] + f[i << 1][j + 1][1] + dis[i << 1 | 1][1] * a[i << 1 | 1]));
            }
        }
    int ans = 0x3f3f3f3f3f3f3f3f;
    for(int i = 1; i <= n; ++i) {
        int res = f[i][1][0];
        for(int j = fa(i, 1), lst = i; ~j; j = fa(j, 1), lst = fa(lst, 1)) {
            if(nxt(lst, 1) <= n) res += dis[nxt(lst, 1)][1] * a[nxt(lst, 1)] + f[nxt(lst, 1)][2][0];
            else res += dis[j][1] * a[fa(j, 1)];
        }
        ans = min(ans, res);
    }
    cout << ans << '\n';

    return 0;
}
```

> 生活在你眼前，而不在于过去。
