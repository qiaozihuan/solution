太思维了！本人使用的不是最优解，但能过。

## Step1 抽象与思考

将 `p` 看为 $1$，`j` 看为 $-1$，计算前缀和 $\text{sum}_i=\sum_{j=1}^{i}a_j$。

设选择区间 $[l,r]$，则要求：

$$\text{sum}_i-\text{sum}_{l-1}\ge0\;\forall\;i\in[l,r]$$

$$(\text{sum}_n-\text{sum}_{i-1})-(\text{sum}_{n}-\text{sum}_{r})\ge0\;\forall\;i\in[l,r]$$

于是可以简化为：

$$\text{sum}_{l-1}\le\text{sum}_i\le\text{sum}_r\;\forall\;i\in[l,r]$$

具体而形象的说，将 `jpppjpjpppjjjj` 的 $\text{sum}$ 用柱状图表示为：

![piJ8pQK.png](https://z1.ax1x.com/2023/11/13/piJ8pQK.png)

则要求 $[l,r]$ 中的 $\text{sum}$ 均在红线和橙线中间，为了方便，我们设 $L=l-1$，$R=r$，要找到 $R-L$ 最大的 $L$ 和 $R$，使得 $\text{sum}_{L}\le\text{sum}_i\le\text{sum}_R\;\forall\;i\in[L,R]$。

## Step2 预处理

处理 $\text{nxt}_i$ 表示 $\text{sum}_j\ge\text{sum}_i\;\forall\;j\in[i,\text{nxt}_i]$ 但 $\text{sum}_{\text{nxt}_i+1}<\text{sum}_i$。

处理这两个变量时可以这样办：

1. 使用树状数组，发现 $\text{nxt}_i=(\min j\;\forall\;j\in[i+1,n]\And \text{sum}_j<\text{sum}_i)-1$，于是从后向前遍历，计算 $\text{nxt}_i$ 后将当前的元素加入树状数组即可（$\text{sum}$ 为下标，$i$ 为元素的值，树桩数组维护前缀最小值）。

这一段预处理复杂度巨大，达到 $O(n\log n)$ 级别，但是能过。

## Step3 计算答案

按照 $\text{nxt}_i$ 进行答案的计算，设左边界为 $L$，我们的右界 $R$ 肯定要满足：

$$\max_{j=1}^{\text{nxt}_i}\text{sum}_j=\text{sum}_R$$

$$\max_{j=R+1}^{\text{nxt}_i}\text{sum}_j<\text{sum}_R$$

因此，我们使用 ST 表进行处理即可。

当然，这一段预处理复杂度巨大，达到 $O(n\log n)$ 级别，但还是能过。

---

感谢伟大的 @[wsc2008](https://www.luogu.com.cn/user/288866) 帮助我找到一个错别字。
