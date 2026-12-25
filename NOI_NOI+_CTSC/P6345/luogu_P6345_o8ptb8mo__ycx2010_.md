### 思路

思维题，先给出结论。

**结论：对于 $h$ 的一个排列，它的接水量为 $w$，那么一定有一种让 $h_n=\max_{j=1}^n\{h_j\}$ 的排列方案使得接水量仍为 $w$。**

> 证明：
> 设 ${premax}_i$ 为 $i$ 的前缀最大值，${sufmax}_i$ 为 $i$ 的后缀最大值。
> 接水量等于 $\sum_{i=1}^n \min\{{premax}_i,{sufmax}_i\} - h_i$ 由于都要减去 $h_i$，所以 $h_i$ 先省略。
> 设 $pos$ 表示 $h$ 的最大值所在位置，若 $i < pos$ 则 $sufmax=h_{max}$，否则 $premax=h_{max}$，
> 那么接水量简化为 $\sum_{i=1}^{pos-1} {premax}_i + \sum_{i=pos+1}^n {sufmax}_i$。
> 若 $i<pos$，设 $b_i = {premax}_i$，否则设 $b_i={sufmax}_i$，我们将所有除了 $pos$ 以外的位置按照 $b_i$ 从小到大排序，最后一个位置为 $h_max$，我们发现新的排列的 ${premax}_i=b_i$，所以接水量一样，结论成立。

于是问题变为删除其中一个 $h_{max}$，求任意排列下不同的前缀最大值之和数量。

观察前缀最大值，若一个数是它前缀中最大的，且不存在与它同样大的，那么称这个点为实点，否则为虚点。

按 $h$ 从小到大的顺序加入排列，那么加入过程中，某些点将会变为虚点，所以加入虚点备选集合，否则它是实点，从虚点备选中拉几个放在该点右侧。

设 $f_{i,j,k}$ 表示加入了所有前 $i$ 个点，备选集合有 $j$ 个点，是否有接水量为 $k$ 的排列。

若该点加入虚点，$f_{i+1,j+1,k}\gets f_{i,j,k}$；否则该点为实点，对于 $0\leq t\leq j$， $f_{i+1,j-t,k+(t+1)\times h_{i+1}}\gets f_{i,j,k}$。

运用类似完全背包的思想，我们可以不用枚举 $t$，而是 $f_{i,j-1,k+h_i}\gets f_{i,j,k}$。

由于这是一个只存在 $01$ 的 dp，可以使用 bitset，复杂度降为 $O(\frac{n^3h}{w})$。

我们发现对于同样高度的一段柱子，最多只有 $1$ 个实点，重新设置 $f_{i,j,k}$ 表示加入了高度小于等于 $i$ 的柱子，设高度为 $i$ 的柱子有 $cnt_i$ 个。

默认所有高度 $i+1$ 的点为虚点，重新定义 $j'$ 为 $i-j$，用 $j'$ 代替 $j$，这样就可以不改变 $j$。

若存在实点，那么 $f_{i,j+1,k+i} \gets f_{i,j,k}$；
然后 $f_{i+1,j,k}\gets f_{i,j,k}$。

时间复杂度 $O(\frac{n^2h^2}{w})$。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2010, H = 55;
bitset<N * H> dp[N];

int main() {
    int n, mx = 0, all = 0;
    scanf("%d", &n);
    vector<int> cnt(55);
    for (int i = 1; i <= n; i ++ ) {
        int h;
        scanf("%d", &h);
        cnt[h] ++ , all += h;
        mx = max(mx, h);
    }
    all -= mx, cnt[mx] -- ;
    dp[0][0] = 1;
    for (int i = 1, sum = 0; i <= 50; i ++ )
        if (cnt[i]) {
            sum += cnt[i];
            for (int j = 0; j < sum; j ++ )
                dp[j + 1] |= dp[j] << i;
        }
    for (int i = all; i <= 100000; i ++ )
        if (dp[n - 1][i])
            printf("%d ", i - all);
    return 0;
}
```
