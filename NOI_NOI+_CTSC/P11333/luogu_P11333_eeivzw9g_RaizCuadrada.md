## 形式化题面

将一个正整数数列 $T_i$ 分为若干连续段，对于每一个 $1\le i\le N$ 的 $i$，代价为之前所有段中最大值的和，形式化地，设 $m$ 为分成的段数，$l_i,r_i$ 为第 $i$ 段的两端点，定义总代价为：

$$\sum_{i=1}^{m}(\max_{j=l_i}^{r_i}T_j)\times(n-l_i+1)$$

## 36pts

显而易见是一道 DP 题。

通过题目可以贪心的得到一条结论：当前段的区间最大值的 $T_i$ 一定比上一段的区间最大值更大，不然包含这一段更优。

因此对所有 $T_i$ 做前缀最大值即可。

设 $f_i$ 表示到第 $i$ 个位置的最小代价，则方程式为：

$$f_i=\min_{j=0}^{i-1}(f_j+(n-j)\times T_i)$$

```cpp
for(int i=1;i<=n;i++){
   t[i]=max(t[i-1],t[i]);
    f[i]=1e18;
    for(int j=0;j<i;j++){
        f[i]=min(f[i],f[j]+(n-j)*t[i]);
    }
}
```

时间复杂度为 $O(n^2)$。

## 100pts

假设决策 $j$ 比决策 $k$ 更优且 $j<k$。

则：

$$f_j+(n-j)\times T_i<f_k+(n-k)\times T_i$$

$$f_j-f_k<(n-k)\times T_i-(n-j)\times T_i$$

$$f_j-f_k<T_i\times (j-k)$$

$$\frac{f_j-f_k}{j-k}<T_i$$

因为 $T_i$ 是求出的前缀最大值，因此一定单调不降，所以可以斜率优化。

我比较喜欢单调队列，代码简洁。

维护决策点单调，每次去掉不优的决策，转移给当前的 $f_i$ 并将 $i$ 放入队列。

```cpp
for(int i=1;i<=n;i++){
    t[i]=max(t[i],t[i-1]);//去前缀最大值
    while(hd<tl&&check(q[hd],q[hd+1])<t[i])hd++;//去除不优的队头
    f[i]=f[q[hd]]+(n-q[hd])*t[i];//转移
    while(hd<tl&&check(q[tl-1],q[tl])>=check(q[tl],i))tl--;//维护单调，去除加入i后不满足单调的队尾
    q[++tl]=i;//加入i
}
```

时间复杂度 $O(n)$。
