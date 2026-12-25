### 写在前面的话

1. 这个做法不是这道题的主流做法，感觉在**紫**左右，请慎重食用
2. 这个做法时间复杂度 $O(n \log n)$，但是跑不满，抢到了当前的最优解
3. 提交记录在[这里](https://www.luogu.com.cn/record/294513886)

### 正文

可以把这个数列分成若干极长相等的子段，然后将每一段按照 $k$ 与相邻段的大小关系分为山谷、山坡、山峰。

考虑先贪心。偶数长度的山谷和山坡可以先全部合并到 $k + 1$，奇数长度的山坡就留下靠近更矮的那一段的一个元素，剩下的 $\text{len} - 1$ 个元素全部合并到 $k + 1$，这样做一定不劣。

这样做了之后可以使数列满足只由长度为奇数的山谷、长度为 $1$ 的山坡连续段、山顶构成。

长度为奇数的山谷的山谷比较特别，因为你无论怎么合并都还会剩下至少一个元素，把数列切成不相关的两半。你要决策这个剩下的元素，它左边向左合并，它右边向右合并，把这个特殊的元素称作分割点。

考虑据此来 DP。定义 $dp_{i, j}$ 表示你已经决策了前 $i$ 个山谷，且第 $i$ 个山谷的分割点右边有 $j$ 个元素时，这个分割点的左边最少的元素个数。

考虑怎么由 $i$ 转移至 $i + 1$。

对于 $dp_{i, j}$，你可以快速算出左边的山坡会有多少个元素，当前山顶还有的元素个数 $t$。构造一个数列 $p$，满足 $p_0 = t$，$p_i = p_{i - 1} + \operatorname{lowbit}(p_{i - 1})$。你向 $dp_{i + 1, k}$（满足第 $i + 1$ 个山谷分割点左边的元素和山顶右边的山坡能恰好合成 $p_j$ 个山顶元素）转移，可以发现这样的转移只有 $O(\log n)$ 个。

但是，那些不能恰好合成 $p_j$ 个山顶元素的呢？可以发现，如果某个值 $x$ 有 $p_j \le x \lt p_{j + 1}$，则 $x \operatorname{and} p_j = p_j$。

那这个有什么用呢？你可以在 $dp_{i + 1}$ 内部进行二次转移，此时你在 $p_j$ 的基础上追加山底元素（假设可以合成 $d$ 个山顶元素，其中 $p_j + d \lt p_{j + 1}$），有 $\operatorname{popcount}(p_j) + \operatorname{popcount}(d) = \operatorname{popcount}(p_j + d)$，相当于你可以直接拿 $\operatorname{popcount}(d)$ 作为山顶长度的变化量。

然后这个 $d$ 还可以用二进制拆分，每次进行追加 $2$ 的整数次幂的转移，可以优化到所有山谷共 $O(n \log n)$。

最后还剩合并后山顶右边的山坡非空这种情况了，这个也是简单的，你直接枚举第 $i + 1$ 个山谷出多少个元素来合成这个山坡，从这个山坡为空的情况转移过来就可以了。记得处理初始时山坡的状态。这个步骤所有山谷共 $O(n)$。

::::info[code]

在食用这份代码前，我要先警告你，代码里使用的定义是 $dp_{i, j}$ 表示你已经决策了前 $i$ 个山谷，且第 $i$ 个山谷的分割点右边有 $j$ 个元素时，这个分割点的左边**执行合并操作的最大次数**
``` cpp
#include <stdio.h>
#include <algorithm>
#include <vector>
#include <list>
constexpr int N = 1000000;
void setmax(int& x, int y) { if (x < y) x = y; }
int n, a[N + 5];
struct segment
{
	int val, len;
	segment(int val, int len) : val(val), len(len) {}
};
std::list<segment> seg;
std::vector<segment> top;
std::vector<std::vector<int> > inc;
int dp[2][N + 5];
int main()
{
	scanf("%d", &n);
	for (int i = 1; i <= n; ++i)
		scanf("%d", a + i);
	for (int i = 1, cnt = 0; i <= n; ++i)
	{
		++cnt;
		if (i == n || a[i] != a[i + 1])
		{
			seg.emplace_back(a[i], cnt);
			cnt = 0;
		}
	}
	seg.emplace_front(-114514, 1);
	seg.emplace_back(-114514, 1);
	for (std::list<segment>::iterator it = seg.begin(); it != seg.end(); ++it)
		if ((it->len & 1) == 0 && std::prev(it)->val > it->val && it->val < std::next(it)->val)
		{
			do
			{
				++it->val;
				it->len >>= 1;
				if (std::prev(it)->val == it->val)
				{
					it->len += std::prev(it)->len;
					seg.erase(std::prev(it));
				}
				if (std::next(it)->val == it->val)
				{
					it->len += std::next(it)->len;
					seg.erase(std::next(it));
				}
			} while ((it->len & 1) == 0 && std::prev(it)->val > it->val && it->val < std::next(it)->val);
		}
	for (std::list<segment>::iterator it = seg.begin(); it != seg.end(); ++it)
		if (it->len >= 2 && std::prev(it)->val < it->val && it->val < std::next(it)->val)
		{
			if (std::next(it)->val == it->val + 1)
				std::next(it)->len += it->len >> 1;
			else
				seg.emplace(std::next(it), it->val + 1, it->len >> 1);
			it->len &= 1;
			if (it->len == 0)
				seg.erase(it--);
		}
	for (std::list<segment>::reverse_iterator it = seg.rbegin(); it != seg.rend(); ++it)
		if (it->len >= 2 && std::prev(it)->val < it->val && it->val < std::next(it)->val)
		{
			if (std::next(it)->val == it->val + 1)
				std::next(it)->len += it->len >> 1;
			else
				seg.emplace(std::prev(it.base()), it->val + 1, it->len >> 1);
			it->len &= 1;
			if (it->len == 0)
				seg.erase(std::prev((it--).base()));
		}
	// 上面是贪心部分
	for (std::list<segment>::iterator it = seg.begin(); it != seg.end(); ++it)
		if (it->val == -114514
			|| std::prev(it)->val > it->val && it->val < std::next(it)->val
			|| std::prev(it)->val < it->val && it->val > std::next(it)->val)
		{
			top.push_back(*it);
			inc.emplace_back();
		}
		else
		{
			inc.back().push_back(it->val);
		}
	int ans = 0;
	for (std::list<segment>::iterator it = seg.begin(); it != seg.end(); ++it)
		if (it->val >= 0)
			ans += it->len;
	// 下面是 DP 部分
	int now = 0, next = 1;
	for (int i = 0; i <= top.size() - 3; i += 2)
	{
		int siz = top[i].len, last = top[i].val;
		int lgap = 2, lneed = 1 << std::min(25, top[i + 1].val - top[i].val);
		inc[i].push_back(top[i + 1].val);
		for (int x : inc[i])
		{
			if (x - last != 1)
			{
				for (int j = last - top[i].val + 1; j < x - top[i].val; ++j)
				{
					if (j >= 25)
						goto end1;
					lgap += 1 << j;
				}
			}
			last = x;
		}
	end1:
		last = top[i + 2].val;
		int rgap = 2, rneed = 1 << std::min(25, top[i + 1].val - top[i + 2].val);
		std::reverse(inc[i + 1].begin(), inc[i + 1].end());
		inc[i + 1].push_back(top[i + 1].val);
		for (int x : inc[i + 1])
		{
			if (x - last != 1)
			{
				for (int j = last - top[i + 2].val + 1; j < x - top[i + 2].val; ++j)
				{
					if (j >= 25)
						goto end2;
					rgap += 1 << j;
				}
			}
			last = x;
		}
	end2:
		for (int j = 0; j <= siz; ++j)
		{
			int delta = 0, topsiz = top[i + 1].len;
			if (j < lgap)
				delta = j + __builtin_popcount(lneed - lgap) - __builtin_popcount(lneed - lgap + j);
			else
			{
				topsiz += (j - lgap) / lneed + 1;
				delta = j + __builtin_popcount(lneed - lgap)
					- __builtin_popcount((j - lgap) % lneed) - (j - lgap) / lneed - 1;
			}
			delta += dp[now][siz - j];
			setmax(dp[next][0], delta + topsiz - __builtin_popcount(topsiz));
			int used = rgap;
			++topsiz;
			while (used <= top[i + 2].len)
			{
				setmax(dp[next][used], delta
					+ used + __builtin_popcount(rneed - rgap) - (used - rgap) / rneed - 1
					+ topsiz - __builtin_popcount(topsiz));
				int ctz = __builtin_ctz(topsiz);
				if (top[i + 1].val - top[i + 2].val + ctz >= 25)
					break;
				used += 1 << (top[i + 1].val - top[i + 2].val + ctz);
				topsiz += 1 << ctz;
			}
		}
		for (int j = 1; j < rgap && j <= top[i + 2].len; ++j)
			setmax(dp[next][j], dp[next][0]
				+ j + __builtin_popcount(rneed - rgap) - __builtin_popcount(rneed - rgap + j));
		for (int bit = 31 - __builtin_clz(top[i + 2].len); bit >= 0; --bit)
		{
			for (int j = 0; j <= top[i + 2].len - (1 << bit); ++j)
				setmax(dp[next][j + (1 << bit)], dp[next][j] + (1 << bit) - 1);
		}

		for (int j = 0; j <= siz; ++j)
			dp[now][j] = 0;
		now ^= next ^= now ^= next;
	}
	printf("%d\n", ans - dp[now][0]);
	return 0;
}
```

::::
