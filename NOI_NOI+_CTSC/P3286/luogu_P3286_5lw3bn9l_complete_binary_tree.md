如果只有一个数，那么最优解肯定是取中位数。

这样暴力 $\text{check}$ 是 $O((R - L) \log_K R)$ 的，肯定过不了。~~实测只能过一个点~~

那么这个结论有什么用呢？

观察可以发现，对于一个数，越远离这个最优点数值肯定越大，解越不优。因为它是一个绝对值 $\sum_{i = 1}^{len} |i - j| \cdot a_i$（$j$ 为定值）的形式。

那么对于每一个数肯定有一个点，使得这个函数的值最小。

于是我们可以先求出所有石子都合并到第 $1$ 堆的代价，然后进行转移，每一次将转移后更优的石子转移一位并减去转移一位所节省的代价。

我们发现这种方法直接计算 $[l,r]$ 较为困难，所以我们可以拆分为 $[1,r]$ 的答案减去 $[1,l - 1]$ 的答案。

详细地，我们分两个 dp（其实是记搜）过程。

- dp1：都移到第 $1$ 堆的代价。

设计状态 `dfs(pos,sum,lim)`。

`pos`：dp 的位置。（从低到高第 `pos` 位）

`sum`：前 `pos - 1` 位的总和。

`lim`：是否顶到上界。

发现 `sum` 很小，所以可以开二维数组 `f[pos][sum]` 进行记搜。（开 `f[55][2005]` 就够了）

那么当它要转移到下一位时，我们需要枚举这位填的数 $i$，由于是把这一位的石子转移到第 $1$ 位，所以这一位的代价是 $i \times ( pos - 1 )$。

当转移到末位的时候，代价就是 `sum`，此时直接 `return sum` 即可。

- dp2：移一位后减少的代价。

跟 dp1 类似，不过多一个状态。

状态：`dfs(pos,to_pos,sum,lim)`。

`to_pos`：表示要从 `to_pos - 1` 转移到 `to_pos`。

此时转移时，如果 `pos < to_pos` 那么代价是 $-i$，否则是 $i$。

形象生动地，我们可以这么理解：

```
    high                  low
pos 9  8  7  6  5  4  3  2  1
to_pos(5)       ^<-^
```

那么 $[1,5)(<pos)$ 的所有代价都增加，$[5,9](\ge pos)$ 的所有代价减小。

由于我们算的是 **代价减小的数值**，所以我们要反过来。

所以是 $<pos$ 的答案减小，$\ge pos$ 的答案增大，就是上面的 $-i$ 和 $i$。

这时如果 $sum$ 是正值，那么说明可以减小；但是如果 $sum$ 是负值，反而增大了，就不用继续了，因为再继续往下搜 $sum$ 只会越来越小，而我们对于这种情况可以直接不选，贡献是 $0$。

然后每一次 $ans$ 减去搜出来的代价就能得到最终代价。

时间复杂度 $O(K\log_K^2 R)$。代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 55, K = 25, SUM = 2005;
typedef long long ll;

int a[N], cnt, k;
ll f[N][SUM], l, r;

ll dfs1( int pos, ll sum, bool lim ) {
    if( !pos ) return sum; //搜到底，回溯
    if( !lim && f[pos][sum] != -1 ) return f[pos][sum]; //记忆化
    ll ans = 0;
    int now = ( lim ? a[pos] : k - 1 ); //顶到上界特殊处理
    //转移的时候由于是到第 1 位所以要加上 i*(pos-1)
    for( int i = 0; i <= now; ++i )
        ans += dfs1( pos - 1, sum + i * ( pos - 1 ), lim && i == now );
    if( !lim ) f[pos][sum] = ans; //记忆化
    return ans;
}

ll dfs2( int pos, int to_pos, ll sum, bool lim ) {
    if( sum < 0 ) return 0; //小于0没必要再搜了（还可能会数组越界）
    if( !pos ) return sum;
    if( !lim && f[pos][sum] != -1 ) return f[pos][sum];
    ll ans = 0;
    int now = ( lim ? a[pos] : k - 1 );
    //转移的时候，小于 to_pos 答案变劣，大于等于答案变优，所以是 - 和 +
    for( int i = 0; i <= now; ++i )
        ans += dfs2( pos - 1, to_pos, sum + ( pos < to_pos ? -i : i ), lim && i == now );
    if( !lim ) f[pos][sum] = ans;
    return ans;
}

ll query( ll x ){
    if( x <= 0 ) return 0;
    memset( a, 0, sizeof a ); cnt = 0; //记得清空！
    while( x ) a[++cnt] = x % k, x /= k;
    memset( f, -1, sizeof f ); //记得清空！
    ll ans = dfs1( cnt, 0, 1 ); //先求并到 1 的答案
    for( int pos = 2; pos <= cnt; ++pos ) {
        memset( f, -1, sizeof f ); //记得清空！重要的事情说三遍！
        ans -= dfs2( cnt, pos, 0, 1 ); //再转移，把更优的转移过来
    }
    return ans;
}

int main() {
    cin >> l >> r >> k;
    cout << query( r ) - query( l - 1 ) << endl; //差分
    return 0;
}
```
