# P12285 [蓝桥杯 2024 国 Python A] 药剂 题解

你有 $N$ 瓶药水，每瓶有个数字。每次随机拿两瓶：

- 一半概率变成两数之和；

- 一半概率变成两数之积。

重复 $N-1$ 次后只剩一瓶。求最终数字的期望，再乘上一大堆系数，取模输出。事实上，他在询问所有结果的和。

容易发现，每个结果都是若干个 $a_i$ 的乘积的倍数和。

思路是将计算分为系数与乘数，分别记为 `dp` 和 `sum`。

定义：

- `dp[i][j]` 表示从 $i$ 个数字中，能合成出“恰好包含 $j$ 个特定数字的乘积”的方案数，或称 $j$ 次项出现的次数。

- `sum[j]` 表示所有大小为 $j$ 的子集的乘积之和，或称随机取 $j$ 个数，相乘的积的和。

$$
ans=\sum dp[N][j]\times sum[j]
$$

从 $i$ 个数字开始，我们要合成出 $j$ 个特定数字的乘积。

第一次操作有两种选择：

**选择 1：丢弃一个不需要的数字**

何为丢弃：相加，然后不出现在乘积项中，成为“丢弃”。

- 有 $i-j$ 个数字不在目标子集中；

- 随便选一个丢掉（和另一个合并，但那个最终不用）；

- 有 $(i-j)\times(i-1)$ 种选法；

- 剩下 $i-1$ 个数字，还要合成 $j$ 个；

- 贡献：$(i-j)\times(i-1)\times dp[i-1][j]$。

**选择 2：合并两个需要的数字**

- 从 $j$ 个目标数字中选 $2$ 个合并；

- 有 $\binom{j}{2}=\frac{j(j-1)}{2}$ 种选法；

- 合并后变成一个，所以剩 $i-1$ 个数字，还要合成 $j-1$ 个；

- 贡献：$\frac{j(j-1)}{2}\times dp[i-1][j-1]$。

所以：

$$
dp[i][j]=(i-j)(i-1)\times dp[i-1][j]+\frac{j(j-1)}{2}\times dp[i-1][j-1]
$$

边界：$dp[1][1]=1$。

---

`sum[j]` 是所有 $j$ 个数字乘积的和。

比如有 $3$ 个数 $a_1,a_2,a_3$：

- $sum[1]=a_1+a_2+a_3$；

- $sum[2]=a_1a_2+a_1a_3+a_2a_3$；

- $sum[3]=a_1a_2a_3$。

这就像背包问题，逐个加入数字：

```cpp
mul[0] = 1;
for (int i = 1; i <= n; i++) {
    for (int j = n; j >= 1; j--) {
        mul[j] += mul[j-1] * a[i];
    }
}
```

时间复杂度 $O(N^2)$，空间 $O(N^2)$。

[提交记录](https://www.luogu.com.cn/record/297222716)

```cpp
#include"bits/stdc++.h"
using namespace std;
const int N=3005;
typedef long long ll;
ll dp[N][N],n,a[N],sum[N],m,ans=0ll;
void add(ll&a,ll b) {
    a=(a+b%m)%m;
}
int main() {
    cin>>n>>m;
    for(int i=1; i<=n; ++i)cin>>a[i];
    dp[1][1]=1;
    for(int i=2; i<=n; ++i)
        for(int j=1; j<=i; ++j) {
            add(dp[i][j],(i-j)*1ll*(i-1)%m*dp[i-1][j]);
            add(dp[i][j],dp[i-1][j-1]*((j-1)*j/2%m));
        }
    sum[0]=1ll;
    for(int i=1; i<=n; ++i)
        for(int j=i; j>=1; --j)
            add(sum[j],sum[j-1]*a[i]);
    for(int i=1; i<=n; ++i)
        add(ans,dp[n][i]*sum[i]);
    cout<<ans<<"\n";
}
```
