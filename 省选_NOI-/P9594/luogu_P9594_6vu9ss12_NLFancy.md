首先尝试刻画一下这个条件。我们先按照左端点排序，那么需要的就是相邻的若干个同色并且没有同色段之间没有交。

于是我们直接设计出一种 dp 式子，记 $dp_{i,j,k}$ 表示考虑完所有起点小于等于 $i$ 的线段，最靠右的线段颜色是 $j$ 且最靠右的点是 $k$ 时的最小值。

那么转移分为两种：

- 选择某个包含这条区间的同色区间转移，这个时候 $j,k$ 都不变，只需要加上 $w$。
- 想外扩展，那么就是就是从所有小于 $k$ 的向 $k$ 转移。

还有一类在两种情况里都有，就是选择一个右端点比当前左端点小的任意区间来转移，也就是 $dp_{i',j',k'}+w\rightarrow dp_{i,j,k}$ 满足 $k'<i$。

然后你就发现所有的操作实际上都是在 $j$ 对应的某个结构上进行区间加，单点修，区间查状物。可以直接使用动态开点线段树。而特殊的情况只需要在 $i=k'$ 的转移结束后把所有的 $dp_{i',j',k'}$ 都转移掉。时间空间复杂度都是 $O(n\log n)$ 的。 

::::success[code]
```cpp
/*
上面就是一个动态开点线段树
*/
    for(int i = 1; i <= m; i++) hs[a[i].l].push_back({{a[i].r, a[i].c}, a[i].w}), hs1[a[i].r].push_back(a[i].c);
    for(int i = 1; i <= hp.size(); i++) {
    	for(auto [x, w] : hs[i]) {
    		int r = x.fi, c = x.se, gt = max(mxx, tr[rt[c]].mx) + w, gt1 = max(mxx, query(rt[c], 1, hp.size(), 1, r)) + w;
    		rt[c] = modify(rt[c], 1, hp.size(), r + 1, hp.size(), w);//一类转移
    		rt[c] = modify1(rt[c], 1, hp.size(), r, gt1), ans = max(ans, gt);//二类转移
		}
		for(int x : hs1[i]) mxx = max(mxx, query(rt[x], 1, hp.size(), i, i));//特殊情况的计算
	}
*/
::::
