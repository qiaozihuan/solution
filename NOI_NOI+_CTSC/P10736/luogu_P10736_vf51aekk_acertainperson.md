## [P10736 [SEERC 2020] Archeologists](https://www.luogu.com.cn/problem/P10736)

### 解题思路
设 $b_i = h_i - h_{i-1}$（$h_0=0$），则 $b_i \in \{-1,0,1\}$，$h_i = \sum_{j=1}^i b_j$。

总价值：
$$\sum p_i h_i = \sum_{j=1}^n b_j \sum_{i=j}^n p_i$$

记后缀和 $suf_j = \sum_{i=j}^n p_i$，问题变为选 $b_j \in \{-1,0,1\}$ 使 $\sum b_j \cdot suf_j$ 最大，且 $\sum b_j = h_n \le 1$。

最优解是：把所有正后缀和加起来（$b_j=1$），但只允许一个正数？这等价于**最大子段和**——即选择一段连续区间 $[l,r]$，其和最大。

因此 $ans = p$ 的最大子段和。

### 复杂度分析
**时间复杂度**：$O(n \log n)$。

**空间复杂度**：$O(n)$。

### 代码
```cpp
#include<bits/stdc++.h>
#define N 250005
using namespace std;
long long n, p[N], sum[N], ans;
priority_queue<long long, vector<long long>, greater<long long>> q;
int main() {
    scanf("%lld", &n);
    for (int i = 1; i <= n; i++) 
        scanf("%lld", &p[i]), sum[i] = sum[i - 1] + p[i];
    q.push(sum[0]);
    for (int i = 1; i <= n; i++) {
        long long mn = q.top();
        if (sum[i] - mn > 0) 
            ans += sum[i] - mn, q.pop(), q.push(sum[i]);
        q.push(sum[i]);
    }
    printf("%lld\n", ans);
    return 0;
}
