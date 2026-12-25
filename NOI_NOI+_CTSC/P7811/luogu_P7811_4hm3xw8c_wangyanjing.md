# Solution

根号分治，设阈值为 $B$。

把询问离线，挂在 $k$ 上。

- $k \le B$：

	注意到暴力枚举 $k$ 的复杂度为 $O(B)$。

	预处理出每个 $k$ 的询问。

	然后直接暴力枚举 $k$，线段树维护这个序列对 $k$ 取模的区间最小值。

	时间：$O(nB + q \log n)$，空间：$O(n)$。

- $k > B$：

	注意到：
	$$
	a_i \bmod k = a_i - \lfloor \frac{a_i}{k} \rfloor k = \min_{xk \le a_i} a_i - xk
	$$
	考虑直接枚举 $x \le \lfloor \frac{V}{k} \rfloor$，然后查区间 $\ge xk$ 的最小的数 $Mn$，然后更新答案。

	然后发现其为一个矩形的形式：$i \in [l,r],a_i \in[xk,V]$。

	考虑枚举值域从大到小扫描线，然后我们只需一个能够单点修改，$O(1)$ 区间 $\min$ 的数据结构。

	考虑猫树套分块，可以做到 $O(n \log n )$ 预处理，$O(\sqrt n)$ 修改，$O(1)$ 查询，空间 $O(n \log n)$。

	那么，扫描线的时间是：$O(\frac{qV}{B} + n \sqrt n)$，空间是 $O(\frac{qV}{B} + n \log n)$。

	扫描线的空间太大了，继续考虑优化。

	在扫描线的时候，查询都是 $xk$ 的形式。

	所以我们查询的时候可以直接枚举当前扫到的这个数的所有因数，这个就是当前扫到的数可更新的所有的 $k$，然后查找对应的 $k$ 的询问，更新答案，记得判 $k > B$，不然时间炸了。

	这样，我们的空间就从 $O(\frac{qV}{B})$ 降为 $O(q)$，考虑时间的变化。

	枚举因数是 $O(V \sqrt V)$，然后更新答案还是 $O(\frac{qV}{B})$，所以还是可以接受。

总时间：$O(nB + q \log n +n \log n+\frac{qV}{B} + n \sqrt n + V \sqrt V)$，$B = \sqrt{\frac{qV}{n}}$ 最优，那么时间为：$O(\sqrt{qVn} + n \sqrt n + V \sqrt V + (n+q) \log n)$，空间是 $O(n\log n + q)$。
