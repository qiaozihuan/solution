拒绝 $\mathcal{O}(\text{能过})$。

这里是复杂度有严格保证的普通莫队加 bitset 做法。读者请确保已经了解[这篇题解](https://www.luogu.com.cn/article/bblhf2se)的做法之后再看。

我们考虑上述题解的做法，显然瓶颈在于每次都使用 ``std :: bitset._Find_first ()`` 导致复杂度出现 $\mathcal{O}(\frac{nq}{\omega})$，非常玄学。

既然这里是瓶颈，就想办法优化这里，我们可以再次进行根号平衡。

具体的，考虑对值域开 $\sqrt{V}$ 个 $\sqrt{V}$ 的 bitset，其中第 $i$ 个 bitset 管辖的值域区间是 $[i\times\sqrt{V},(i+1)\times\sqrt{V}-1]$。如果某一位是 $1$，代表这个位置所对应的数不在当前区间中，否则在。

所以我们只需要维护每个 bitset 是否全为 $0$，显然单次扩展至多改变 $1$ 个 bitset 的情况，这个东西就可以开个数组每次 $\mathcal{O}(1)$ 进行维护，那么修改操作还是 $\mathcal{O}(n\sqrt{n})$ 的。

接下来是询问，就非常简单了。考虑每次先扫遍所有的 bitset，找到第一个不全是 $0$ 的，然后在这个 bitset 里面再 ``_Find_first ()`` 就好了。

$\mathcal{O}(n\sqrt{m}+\frac{m\sqrt{V}}{\omega})$。
