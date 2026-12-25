### 思路分析

可以看出符合 $h_i < h_{i+1} + 2$ 的排列有一个特点：一定是将一个顺序序列分成多个部分，并将每个部分都逆转。比如 $[1,2,3,4,5]$ 的 1 到 3 和 4 到 5 分别反转，就是 $[3,2,1,5,4]$。

注意：接下来所有的下标表示的都是值域，并不是序列的坐标，而是序列中的值！

如果我们能求出将原序列的 $[l,r]$ 部分交换成全部反转所需的步骤（记作 $g_{l,r}$），就可以用 dp 解决此题。定义 $f_i$ 表示只考虑 $[1,i]$ 的**值域**区间所需的最小步骤，那么可以通过枚举最后一段连续下降序列的长度来转移，即：$f_i\leftarrow\min_{j=1}^{i - 1}{(f_{j}+g_{j+1,i})}$。

剩下的问题就是考虑怎么快速求 $g$。

在目标序列中，$[l,r]$ 如果是一段连续下降区间，那么 $[l,r]$ 内部会产生全部 $\frac{(r - l + 1) \times (r - l)}{2}$ 个逆序对，但是 $[l,r]$ 与 $[1,l-1],[r+1,n]$ 之间**不会产生任何逆序对**。

我们可以枚举出原序列的 $[l,r]$ 内部还差多少个逆序对没产生（有多少个“顺序对”），以及 $[l,r]$ 与外部产生了几个多余的逆序对，则 $g_{l,r}$ 就是**内部“顺序对”与外部逆序对之和。**

而逆序对和顺序对本身是很好统计的。以逆序对为例：用 $b_{i,j}$ 表示在原序列中 $i$ 和 $j$ 两个数是否产生了逆序对，那么对 $b$ 做二维前缀和得到 $s$，$s_{i,j}$ 就表示第一个数小于等于 $i$，第二个数小于等于 $j$ 的逆序对个数。

逆序对对于 $g_{l,r}$ 的贡献（即 $[l,r]$ 与外部的逆序对）就是 $s_{r,l-1}-s_{l-1,l-1}$。

注意，这里我们只考虑了 $[l,r]$ 与 $[1,l-1]$ 之间的逆序对。为什么不考虑 $[r+1,n]$ 呢？是因为在计算后面的 $g$ 时，自然会统计到 $[l,r]$ 与 $[1,l-1]$，如果多考虑反而会重复。

### AC 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

#define FILE_IO
namespace io {...};
using namespace io;

const int maxn = 5e3 + 5;

int n;
int h[maxn];
int rev[maxn][maxn], drev[maxn][maxn], dp[maxn];

int calc(int l, int r) {
    int res = 0;
    res += (drev[r][r] - drev[l - 1][r] - drev[r][l - 1] + drev[l - 1][l - 1]);
    res += rev[r][l - 1] - rev[l - 1][l - 1];
    return res;
}

int main() {
    // freopen("photo.in", "r", stdin);
    // freopen("photo.out", "w", stdout);
    read(n);
    for (int i = 1; i <= n; i++) {
        read(h[i]);
    }
    for (int i = 1; i <= n; i++) {
        for (int j = i + 1; j <= n; j++) {
            if (h[i] > h[j]) rev[h[i]][h[j]]++;
            else drev[h[i]][h[j]]++;
        }
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            drev[i][j] += drev[i][j - 1] + drev[i - 1][j] - drev[i - 1][j - 1];
            rev[i][j] += rev[i][j - 1] + rev[i - 1][j] - rev[i - 1][j - 1];
        }
    }
    memset(dp, 0x3f, sizeof dp);
    dp[0] = 0;
    for (int i = 1; i <= n; i++) {
        for (int j = i; j >= 1; j--) {
            dp[i] = min(dp[i], dp[j - 1] + calc(j, i));
        }
    }
    write(dp[n]);
	return 0;
}
```
