考点：dp、前缀和、单调队列。

**$\color{orange}{64}$ pts**

设 $dp_{i,j}$ 表示最后一次合并时选择的段落为 $[j+1,i]$ 的情况下，前 $i$ 个数任意合并后答案的最小值。

可以枚举前一个转移状态 $dp_{j,t}$，满足 $\sum\limits_{i=t+1}^ja_i\leq\sum\limits_{i=j+1}^ia_i$，并让 $dp_{i,j}$ 从所有符合条件的 $dp_{j,t}$ 转移而来。具体地，其转移方程式为：

$$dp_{i,j}=\min\limits_{j=1}^{i-1}(\min\limits_{0\leq t<j,\sum\limits_{i=t+1}^ja_i\leq\sum\limits_{i=j+1}^ia_i} dp_{j,t})+\sum\limits_{i=j+1}^ia_i$$

注意到 $t$ 的下限是单调的，可以用指针搞定，而 $dp_{j,t}$ 的 $\min$ 可以用后缀 $\min$ 求出。

```cpp
for (int i=1;i<=n;i++){
    dp[i][0]=sq(pre[i]);
    for (int j=1,t=0;j<i;j++){
        while (pre[j]-pre[t]>pre[i]-pre[j]&&t<j)
            t++;
        if (t>=j) dp[i][j]=4e18;
        else dp[i][j]=dp[j][t]+sq(pre[i]-pre[j]);
    }
    for (int j=i-2;j>=0;j--)
        dp[i][j]=min(dp[i][j],dp[i][j+1]);
}
```

**$100$ pts**

考虑证明 $dp_{i,j}\geq dp_{i,j-1}$ 的正确性。

因为 $(a+b)^2\geq a^2+b^2$，意味着数列在能多分段的时候就应该分段。而对于三个节点 $l,t,r$ 满足 $l<t<r$，若 $\sum\limits_{i=l}^{t-1}a_i\leq\sum\limits_{i=t}^{r}a_i$，则一定有 $\sum\limits_{i=l}^{t}a_i\leq\sum\limits_{i=t+1}^{r}a_i$，原因显然。而因为 $\sum\limits_{i=l}^{t-1}a_i\leq\sum\limits_{i=t+1}^{r}a_i$，且对于任意正整数常数 $y$，当 $x$ 增大，$(x+y)^2-x^2=xy+y^2$ 的值也会增大，所以将 $a_t$ 归于左段更优。证毕。

改令 $f_i$ 为前 $i$ 个值分段的答案。当 $f(x)>f(y)$ 且 $x<y$ 时，说明将前 $y$ 个值分段时，最后一段的前端覆盖 $x$ 会更优。排除这些存在一个 $y$ 使得条件成立的 $x$ 节点后，$f$ 数值单调。

至此，令 $ls[i]$ 为 $i$ 为右端的段的最优左端，使用单调队列即可，只需要弹掉队列左边区间和不符合条件的位置，并维护右端的单调性。可以用 `__int128` 和手写双端队列避免过度卡常。

```cpp
for (int i=1;i<=n;i++){
    while (l<r&&2*pre[q[l+1]]-pre[ls[q[l+1]]]<=pre[i]) l++;
    ls[i]=q[l];
    while (l<=r&&2*pre[q[r]]-pre[ls[q[r]]]>=2*pre[i]-pre[ls[i]]) r--;
    q[++r]=i;
}
```
