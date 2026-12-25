比较暴力的做法（

令 $pre_i,suf_i$ 分别表示前缀、后缀的最大高度，容易发现每个点的水量就是 $\min(pre_i,suf_i)-h_i$，显然可以分开计算。

考虑每个点会成为哪些点前项的值，其实就是把比它大的数放到另一边就会有贡献。令 $L_i,R_i$ 分别表示 $i$ 左右第一个比它高的点，若 $L_i=0$，则它会产生 $(R_i-i)h_i$ 的贡献，$R$ 同理。其实就是一个单调栈。将最大值固定到首位可以只考虑一个方向。

那么怎么生成一个单调栈呢，从大到小依次插入这些数即可，可以入栈显然仅当它比所有前面的数的位置都靠右。于是可以列出 dp，$f_{i,j,k}$ 表示放到第 $i$ 个柱子，当前最靠右的柱子位于 $j$，此时 $k$ 能否表示。转移即为：

$$f_{i,j,k}=f_{i-1,j,k}\operatorname{or} f_{i-1,j-t,k-t\times h_i}$$

用 bitset 可以优化到 $O(\dfrac{n^4h}{w})$，但是还不够。然后你会发现这个式子和完全背包一模一样。。。所以按顺序每次只推一下就行了（只考虑 $t\le1$）。

时间复杂度 $O(\dfrac{n^3h}{w})$，注意当 $j<i$ 时 $f_{i,j}$ 不合法。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 505;
const int M = 55;
int n, sum, a[N];
bitset<N * M> f[N];
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n;
    for (int i = 1, x; i <= n; i++)
        cin >> x, sum += x, a[i] = x;
    sort(a + 1, a + 1 + n, greater<int>());
    f[1][0] = 1;
    for (int i = 2; i <= n; i++)
    {
        for (int j = 1; j <= n; j++)
            f[j] |= f[j - 1] << a[i];
        f[i - 1].reset();
    }
    for (int i = 0; i <= n * 50; i++)
        if (f[n][i])
            cout << i - sum + a[1] << ' ';
    cout << '\n';
    return 0;
}
```
