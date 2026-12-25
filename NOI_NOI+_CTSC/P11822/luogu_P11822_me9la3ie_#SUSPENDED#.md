美味的根号分治，但被本奶龙写了一个神秘做法过了。


---

Solution：

首先明显可以贪心，对于每个 $k$ 从后往前分段，每段的长度在不小于上一段的情况下尽可能短。那么只需要预处理一下前缀和，然后二分。但是这样的做法时间复杂度是 $O(n^2 \log n)$ 的，也很容易被卡，比如类递减序列就可以让我们超时。

考虑观察，感性理解，$a_i \geq a_{i-1}$ 的情况一定不多，所以对每个位置的查询中的连续段并不多。

而且我们打表可以发现，给定 $r$ 查询的非 $[0,r]$ 区间的后面一段的和基本是单调递增的。所以直接对每次查询的上一次查询、和上上一次查询记忆化，那么就可以直接快速回答查询。

注意更新时上一次查询和上上一次查询分别是什么值。

---

Main code：


```cpp
pii solve(int x, int y) {
	if(s[x] - y <= 0 || x == 0) return {0, 0};
	if(c1[x] == y) return r1[x];
	if(c2[x] == y) return r2[x];
	int t = lower_bound(s + 1, s + x + 1, s[x] - y) - s;
	pii tmp = solve(t - 1, s[x] - s[t - 1]);
	tmp.F += 1ll * (tmp.S + 1) * t, tmp.S++;
	if(c1[x] == -1) c1[x] = y, r1[x] = tmp;
	else if(c2[x] == -1) c2[x] = y, r2[x] = tmp;
	else c1[x] = c2[x], r1[x] = r2[x], c2[x] = y, r2[x] = tmp;
	return tmp;
}
```
