动态规划死活过不去，发现假了，考虑贪心。

一种贪心策略是，按照 $\max (a_i, b_i)$ 从小到大排序，如果相等，那么按照 $a_i$ 从小到大排序，如果还是相等，那么 $b_i$ 从小到大排序。

接下来，我们能选就选。

时间复杂度 $O(n\log n)$，瓶颈在排序。

:::info[证明]
考虑二元组 $(a, b)$ 与 $(x, y)$。

- 对于 $\max (a, b) > \max (x, y)$。

那么先选后者一定不会更劣。

因为选完后者，当前能力值可能能选前者。如果选不到，那么选完前者也一定不能选后者。

- 对于 $\max (a, b) = \max (x, y), a > x$。

先尝试能不能选到较小的，变成了最大值也没关系，因为第一维为最大值的都可以选。

一定比先变成最大值而浪费一些选到较小的机会更劣。

- $\max (a, b) = \max (x, y), a = x, b > y$。

每次将能力值变化得更小一定不会更劣。

:::

:::success[Code]
```c++
struct edge {
	i64 x, y, d;
	
	bool operator < (const edge& nex) const {
		return d == nex.d ? (x == nex.x ? y < nex.y : x < nex.x): d < nex.d;
	}
} s[MAXN];

i64 n, b[MAXN], cnt, ans, bx;

int main() noexcept{
	read (n);

	for (i32 i = 1; i <= n; i++) 
		read (s[i].x, s[i].y), s[i].d = std::max (s[i].x, s[i].y);
	
	std::sort (s + 1, s + n + 1);
	
	for (i32 i = 1; i <= n; i++)
		if (bx <= s[i].x)
			ans ++, bx = std::max (bx, s[i].y);
	
	put (ans);
    return 0;
}
```
:::
