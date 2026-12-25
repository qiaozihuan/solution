几乎是 Raney 引理的模板题了。

Raney 引理：对于一个和为 1 的整数数列，对于其所有循环移位，有且仅有一个满足所有前缀和都是正数。

$\text{proof.}$

记 $S_i=\sum_{k=1}^ia_i$，破环为链，作出若干个 $a_i$ 接在一起时的 $(S_i,i)$ 图像如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/5kxvhji2.png)

发现图像被两条斜率为 $\dfrac{1}{n}$ 的直线夹在中间，只需要取与下面那一条相切的点作为起点往右取 $n$ 个，发现恰好满足条件，接下来只要证除了这样构造外其他构造方式必然失败。考虑过起点的斜线，发现不管如何必存在一个点使得 $S_x\leq \dfrac{x}{n}$，也就是说 $S_x\leq 0$，于是命题得证。

对于这道题，我们假设普通牌的 $w$ 为 0，题目条件转化为

$$1+\sum_{i=1}^kw_i-k\geq 0$$

对所有 $1\leq k\leq m$ 均成立，于是对所有 $i$ 有 $w_i\leftarrow w_i-1$，问题转化为 $w_i$ 的所有前缀和为正，可是这样 $\sum_{i=1}^mw_i$ 为 0，考虑转化，想到在前面加一个 1，但是这样做 1 不一定在最前面，与我们的假设不符。我们需要加上一个数使得这个数是最小的，也就是加上 -1，然后整个数列倒过来，每个数取反，此时 1 就是最小数，于是最小值要么是新加的 -1 要么是别的比 -1 更小的，与原本的状态能产生对应，于是这样算就是对的。然后就是算组合数。每个圆排列都对答案贡献了 1 的答案，但是还要除去加上的 -1 的影响也就是 $m-n+1$，于是

$$\text{Ans}=\dfrac{m!}{m-n+1}$$

就做完了。

```cpp
#include <bits/stdc++.h>
using namespace std;
signed main()
{
 cin.tie(0)->sync_with_stdio(false);
 cout.tie(0);
 int n, m = 0;
 cin >> n;
 for (int i = 1, w; i <= n; i++) cin >> w, m += w;
 long long ans = 1;
 for (int i = 1; i <= m; i++)
  if (i != m - n + 1) ans = ans * i % 998244353;
 cout << ans;
 return 0;
}
```
