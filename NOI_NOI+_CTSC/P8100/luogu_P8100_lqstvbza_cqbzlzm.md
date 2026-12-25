### Description

有 $n$ 堆草，每堆草高度 $h_i$，若两个相邻草堆高度差正好为 1，就可以交换两堆草高度。

求若干次操作后，可以得到多少种序列。

### Solution

若两队草高度差大于等于 2，那么久永远不能跨越。

考场上我的思路是从低到高枚举草的高度 $h$，单独求 $h$ 和 $h+2$ 的贡献，但不同贡献无法合并。

考虑更宏观地看问题，把奇数串成一串，偶数串成一串，相邻地不同奇数或偶数是无法交换的。

要想到答案其实是有向图的拓扑序计数。

除了上述限制，还有奇偶之间的限制，算出偶数能交换到的最远奇数（奇数同理）就好办了（只与绝对值差小于等于 1 的数交换）。

然后就简单了，设 $dp_{i,j}$ 表示填了前 $i$ 个奇数，前 $j$ 个偶数，那么下一个数可以填奇数或偶数，都很简单。

### Code

```cpp
scanf("%d", &n);
for (int i = 1; i <= n; i ++) scanf("%d", &a[i]);
cnt[0] = cnt[1] = 0;
for (int i = 1; i <= n; i ++) {
    cnt[a[i] & 1] ++;
    idx[a[i] & 1][cnt[a[i] & 1]] = i;
}
for (int i = 1; i <= n; i ++) {
    pre[i] = 0;
    for (int j = i; j >= 1; j --) {
        if ((a[i] & 1) != (a[j] & 1) && abs(a[i] - a[j]) > 1) {
            pre[i] = j;
            break;
        }
    }
}
for (int i = 0; i <= cnt[0]; i ++)
    for (int j = 0; j <= cnt[1]; j ++)
        dp[i][j] = 0;
dp[0][0] = 1;
for (int i = 0; i <= cnt[0]; i ++) {
    for (int j = 0; j <= cnt[1]; j ++) {
        if (pre[idx[0][i + 1]] <= idx[1][j]) dp[i + 1][j] = ((ll)dp[i + 1][j] + dp[i][j]) % mod;
        if (pre[idx[1][j + 1]] <= idx[0][i]) dp[i][j + 1] = ((ll)dp[i][j + 1] + dp[i][j]) % mod;
    }
}
cout<<dp[cnt[0]][cnt[1]]<<endl;
```
