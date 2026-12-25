# 前言

一道非常不错的题！

# 题解

先找题目性质，然后发现操作一可以合并，所以只用考虑如何快速做完操作一并得到操作二的答案。先考虑如何在动态序列上维护颜色段，我们可以维护满足 $col_{i-1}=col_{i}=col_{i+1}$ 的数量再用总数减去就是答案。对于区间的端点我们暴力判断就行因为不会超过 $O(\log n)$。那么操作一又如何处理呢？

考虑每次操作后有的区间会交换但是有的却**保持相对静止**，然后建议随便写几个数用纸和笔手摸一下操作。

![](https://cdn.luogu.com.cn/upload/image_hosting/zhs3e544.png)

你会发现我其实是把 $[0,1]$ 这个区间平移到了 $[6,7]$，其他可以类比。试想对于线段树上一段长度为 $len$ 的区间，我做操作一后出现的情况只会有 $len$ 种。设异或上 $sum$，若 $sum>len$ 其实就可以看成 $sum\bmod len$，因为把这些东西都放在二进制下你会发现他多出来的那些数位上的一都没有用，而 $sum$ 取零到 $len-1$ 时序列的变换方式又互不相同，所以有 $len$ 种情况。然后我其实可以直接把这些情况记下来。时间复杂度是 $\sum_{i=0}^{2^i\le len}\frac{len}{2^i}=2\times len$ 的，所以建树总复杂度还是 $O(n\log n)$ 的。

然后其实就直接在线段树上走就行了，对于查询到的区间，若当前操作的值小于等于就可以直接把答案取出来，否则就需要**平移**到同一层的某个点上，调用它的答案。对于平移操作我们又如何处理呢？

我们可以记录一个数组 $jump_{l,i}$ 代表序列上左端点是 $l$ 且线段树节点大小为 $2^i$ 的点是谁，然后跳的时候相当于二进制下**数位小于等于当前走到的点**就直接调用平移后的答案，大于等于的部分就异或上区间左端点直接跳，最后中点的答案就暴力合并即可。

（如果有点晕建议结合上面的图画一下）

# 代码：

```cpp
void bld(int x, int l, int r){
	int len = r - l, mid = l + r >> 1;
	jump[l][lg[len]] = x; f[x].rsz(len);
	if(l + 1 == r)return;
	bld(ls, l, mid), bld(rs, mid, r);
	for(int i = 0; i < len; ++i)
		if(i < (len >> 1))f[x][i] = f[ls][i] + f[rs][i] + (a[mid - 1 ^ i] == a[mid ^ i]);
		else f[x][i] = f[ls][i - (len >> 1)] + f[rs][i - (len >> 1)] + (a[mid - 1 ^ i] == a[mid ^ i]);
}
int qry(int x, int l, int r, int ql, int qr){
	if(ql <= l and r - 1 <= qr)return f[jump[l ^ (opt >> lg[r - l] << lg[r - l])][lg[r - l]]][opt % (1 << lg[r - l])];
	int mid = l + r >> 1, ansl(0), ansr(0); bool fl(false), fr(false);
	if(ql < mid)fl = true, ansl = qry(ls, l, mid, ql, qr);
	if(mid <= qr)fr = true, ansr = qry(rs, mid, r, ql, qr);
	return fl ? (fr ? (ansl + ansr + (a[mid ^ opt] == a[mid - 1 ^ opt])) : ansl) : ansr;
}
```
