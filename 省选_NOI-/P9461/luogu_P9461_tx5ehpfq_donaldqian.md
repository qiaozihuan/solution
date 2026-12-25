提交时第 $5$ 优解。

首先不难证明一个区间的最小众数一定是 $1$ 或第一个数。
> 证明：假设区间开头是 $x$，首先有 $1$ 的出现次数一定 $\ge$ 所有 $<x$ 的数的出现次数。其次有 $x$ 的出现次数一定 $\ge$ 所有 $>x$ 的数的出现次数。得证。

其次考虑到如下事实：\
若你选择的区间（从 $x$ 到 $y$）形如：
$$
x,x+1,\dots,a_l,\dots,a_{l+1},\dots,1,2,\dots,y,y+1,\dots,a_r
$$
当且仅当 $x\le \min\{a_l,a_{l+1},\dots,a_r\}$ 且 $x\le y$ 时最小众数是 $x$，否则是 $1$。

那么可以写出
$$
ans=\sum\limits_{i=1}^n\sum\limits_{j=1}^{i-1}\{\sum\limits_{x=1}^{f_{j,i}}[x(a_i-x+1)+1\times(x-1)]+(a_j-f_{j,i})\times a_i\}+sum_i
$$
其中 $f_{l,r}$ 表示 $[a_l,a_r]$ 中最小值，$sum_i$ 表示 $l=r=i$ 时的答案。\
整理，我们有：$x(a_i-x+1)+1\times(x-1)=a_i\times x-(x-1)^2$。\
然后我们发现可以在枚举 $i$ 时用单调栈记录每个后缀最小值，同时记录 $\sum\limits_{j=1}^{i-1}\sum\limits_{x=1}^{f_{j,i}}x$、$\sum\limits_{j=1}^{i-1}\sum\limits_{x=1}^{f_{j,i}}(x-1)^2$、$\sum\limits_{j=1}^{i-1}(a_j-f_{j,i})$，然后就做完了。
```cpp
ll sum1 (int x) { return (ll)x * (x + 1) / 2; }
ll sum2 (int x) { return (ll)x * (x + 1) * (2 * x + 1) / 6 % mod; }

for (int i = 1; i <= n; i++) sum[i] = md (sum[i - 1] + a[i]);
for (int i = 1; i <= n; i++) {
    while (tp > 0 && a[q[tp]] > a[i]) {
        S1 = md (S1 - (q[tp] - q[tp - 1]) * sum1 (a[q[tp]]) % mod + mod);
        S2 = md (S2 - (q[tp] - q[tp - 1]) * sum2 (a[q[tp]] - 1) % mod + mod);
        S3 = md ((S3 - (sum[q[tp]] - sum[q[tp - 1]]) + (ll)a[q[tp]] * (q[tp] - q[tp - 1])) % mod + mod);
        tp--;
    }
    S1 = (S1 + (i - q[tp]) * sum1 (a[i])) % mod;
    S2 = (S2 + (i - q[tp]) * sum2 (a[i] - 1)) % mod;
    S3 = md ((S3 + (sum[i] - sum[q[tp]]) - (ll)a[i] * (i - q[tp])) % mod + mod);
    ans = md ((ans + a[i] * S1 - S2 + a[i] * S3 - sum1 (a[i] - 1)) % mod + mod);
    q[++tp] = i;
}
```
