> 给长一个长 $n$ 的序列，$q$ 次询问，每次给定一个区间，求有多少 $k$ 满足区间 $[l,r]$ 可以划分为 $k$ 段 $\operatorname{mex}$ 值相等的子段。
>
> $1 \le n,q \le 6\times 10^5$。

静态区间 $\operatorname{mex}$ 原来可以 polylog 的吗。

首先一点简单的观察，如果能构造出 $k$ 个子段的答案，那么 $k-1$ 个子段只要合并其中两个即可，因此我们只要求出最大的 $k$；假设划分为 $2$ 个子段，两个子段的 $\operatorname {mex}$ 一定相同，而且都等于原区间的 $\operatorname {mex}$，容易放到值域上感性理解，那么显然可以推广到 $k$ 个子段，因此我们只需要求出区间最多可以划分为多少段与原区间 $\operatorname{mex}$ 相同的区间即可。

这种问题考虑极小 $\operatorname{mex}$ 区间，即不存在 $[l',r'] \subset [l,r]$，$\operatorname{mex}(l,r) = \operatorname{mex}(l',r')$。

一个简单的推论，极小 $\operatorname{mex}$ 区间的数量级为 $O(n)$，根据定义极小 $\operatorname{mex}$ 区间之间不会包含，考虑钦定 $a_l > a_r$，那么一个 $l$ 只会唯一对应一个 $r$，$a_l < a_r$ 同理，所以总数只有 $O(n)$ 个。

其实上面的推论只是为了保证复杂度的，我们接着考虑如何找出所有极小 $\operatorname{mex}$ 区间。首先，对于 $l=1$，我们可以 $O(n)$ 一次求出所有 $[1,r]$ 的 $\operatorname{mex}$ 来，然后只需要能从 $l=1$ 推到 $l=2$，记 $\text{nxt}_i$ 表示 $i$ 的下一个值为 $a_i$ 的位置，那么 $l$ 的右移相当于所有后缀集合删掉一个数，显然影响的区间只有 $(i,\text{nxt}_i)$ 中 $\operatorname{mex} > i$ 的位置，而因为后缀 $\operatorname{mex}$ 的单调性，这些位置还是 $(i,\text{nxt}_i)$ 的一个后缀。而我们可以线段树二分找到这些开头位置，再一次推平即可。但我们是要找出所有的极小 $\operatorname{mex}$ 区间，于是要对这段区间内所有不同的 $\operatorname{mex}$ 值都找一遍，再将其删掉，类似 ODT 的过程，但是这里使用线段树实现。此处其实也可以类比 ODT 来理解极小 $\operatorname{mex}$ 区间只有 $O(n)$ 个这个结论。

然后，我们还需要求出每个区间的 $\operatorname{mex}$，发现上述过程我们已经解决了这个问题，将询问区间挂在左端点上，每次单点查询即可。

到这里，我们已经完成了所有预处理操作，然后来考虑如何找出一段区间内尽量多的极小 $\operatorname{mex}$ 区间，显然每次选择左端点最靠左的最优，记得不相交，但是暴力跳是 $O(n)$ 的，倍增优化即可，复杂度 $O(n\log n)$。

[$\text{Submission}$](https://www.luogu.com.cn/record/243751466)
