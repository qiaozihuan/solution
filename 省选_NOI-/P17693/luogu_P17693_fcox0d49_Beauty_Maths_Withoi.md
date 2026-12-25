## 题目大意：
给定 $n$ 和数组 $x, y$。

求满足对于每个$v= a_j$ 都有 $j\ge x_v$ 或 $\max_{1\le k<j}a_k\ge y_v$ 的 $1 \sim n$ 的一个排列 $a$ 的个数。

## 解题思路：
提供一种 dp 做法。

**状态定义**

定义 $dp_{i,m}$ 表示长度为 $i$ 的合法序列中，前缀最大值恰好为 $m$ 的方案数。

第一个位置之前没有任何元素，所以只能满足 $1\ge x_m$，即 $x_m=1$。

因此：

$$
dp_{1,m}=\begin{cases}1,&x_m=1,\\0,&x_m\ne1.\end{cases}
$$

**状态转移**

假设当前已经构造了长度为 $i$ 的合法序列，前缀最大值为 $m$，接下来填位置 $t=i+1$。

定义 $C(t,m)$ 表示值不超过 $m$、并且能够填入位置 $t$ 的元素数量。

由于此前的 $i$ 个元素都不超过 $m$，而且随着位置增加和前缀最大值保持不变，它们仍然满足可填入条件。因此，如果这次选择的元素不超过 $m$，前缀最大值仍然为 $m$，可供选择的元素数量就是 $C(t,m)-i$。

于是，保持最大值不变的转移为

$$dp_{t,m}\mathrel{+}= dp_{t - 1, m}\bigl(C(t,m)-(t-1)\bigr)$$

另一种情况是新加入的元素 $v$ 大于原最大值 $m$，使新的最大值变成 $v$。

此时只要求 $x_v\le t$ 或 $ m\ge y_v$。

因此，所有使最大值变成 $v$ 的转移之和为

$$S(t,v)=\begin{cases}\displaystyle\sum_{m=1}^{v-1}dp_{t - 1, m}&x_v\le t,\\\displaystyle\sum_{m=y_v}^{v-1}dp_{t - 1, m}&x_v>t,\ y_v<v,\\0&x_v>t,\ y_v\ge v\end{cases}$$

最终转移为

$$dp_{t, v} = dp_{t - 1, v} \bigl (C(t,v)-(t-1)\bigr) + S(t,v)$$

每一轮用前缀和就能在 $O(n)$ 时间内计算所有 $S(t,v)$。

**快速计算 $C(t,m)$**

换个角度计算不能填入的元素数量 $B(t,m)$。那么 $C(t,m)=m-B(t,m)$。

固定一个元素 $u$，它会被计入 $B(t,m)$ 的条件是 $u\le m<y_u,x_u>t$。

因此，若 $y_u>u$，它会对区间 $[u,y_u-1]$ 贡献 $1$。当 $t$ 达到 $x_u$ 时，这个贡献就消失。

想到用差分数组维护这些区间贡献。每次增加位置 $t$ 时，撤销所有 $x_u=t$ 的区间，再扫描一次差分数组，就能在 $O(n)$ 时间内计算出所有 $C(t,m)$。

**答案**

综上，最终答案为故答案为：

$$\sum_{m=1}^{n}dp_{n - 1, m} \bmod 998244353$$

## [AC](https://www.luogu.com.cn/record/302542894) 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;

const long long mod = 998244353LL;
int n;

void Solve(){
    cin >> n;
    vector<long long> dp(n + 1, 0), ndp(n + 1, 0), pre(n + 1, 0);
    vector<int> x(n + 1), y(n + 1), e(n + 1, 0), diff(n + 2, 0);
    for (int i = 1; i <= n; i++)
        cin >> x[i];
    for (int i = 1; i <= n; i++) 
        cin >> y[i];
    if(n == 1){
        cout << 1 << "\n";
        return;
    }
    vector<vector<int>> bx(n + 1); // 按 x[v] 分组，方便在 t 达到 x[v] 时撤销区间贡献。
    for (int i = 1; i <= n; i++)
        bx[x[i]].push_back(i);
    for (int i = 1; i <= n; i++) {
        if (x[i] > 1 && y[i] > i) {
            ++diff[i];
            --diff[y[i]]; // 差分数组：初始维护 x[v] > 1 的区间贡献。
        }
    }
    // 初始化 dp 数组
    for (int i = 1; i <= n; i++)
        if (x[i] == 1) 
            dp[i] = 1;
    for(int t = 2; t <= n - 1; t++){
        int bad = 0;
        pre[0] = 0; 
        for (int v : bx[t]) {
            if (y[v] > v) {
                --diff[v];
                ++diff[y[v]];
            }
        }
        for (int m = 1; m <= n; m++) {
            bad += diff[m];
            e[m] = m - bad;
        }
        for (int i = 1; i <= n; i++)
            pre[i] = (pre[i - 1] + dp[i]) % mod; // 维护当前 dp 的前缀和
        fill(ndp.begin(), ndp.end(), 0);
        for (int i = 1; i <= n; i++) {
            long long w = dp[i] * max(0, e[i] - t + 1) % mod, add = 0;
            if (x[i] <= t) 
                add = pre[i - 1];
            else if (y[i] < i)
                add = (pre[i - 1] - pre[y[i] - 1] + mod) % mod;
            ndp[i] = (w + add) % mod;
        }
        dp.swap(ndp);
    }
    long long ans = 0; // 计算最终答案
    for (int i = 1; i <= n; i++)
        ans = (ans + dp[i]) % mod;
    cout << ans << "\n";
}

int main(){
	//freopen(".in", "r", stdin);
	//freopen(".out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int T = 1;
    cin >> T;
	while(T--)
		Solve();
	return 0;
}


```
