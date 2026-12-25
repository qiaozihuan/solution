首先有个大暴力：每次暴力 OR 两个数，如果它们都是 $1$ 就返回 $1$，都是 $1$ 需要用 AND 检验，返回 $1$ 需要把所有 AND 再取 OR。但这太暴力了。

研究样例的 $n = 4$ 的构造，发现它巧妙地利用了初始存在 $\geq 3$ 个 $1$ 的特性：先两两 OR 配对，仍然剩下 $\geq 2$ 个 $1$。显然在分治树的底层要尽可能减少操作次数的常数，所以我们就先将原问题转化为判断 $64$ 个数中是否存在 $\geq 2$ 个 $1$。在此基础上使用上述暴力，可以获得大约 $60$ 分（$2N - O(1)$ 次操作）。

---

思考一下，如果存在 $\geq 2$ 个 $1$，两个 $1$ 的位置必然在至少一位上不同。

那么有一个新的大暴力：枚举一个位 $0 \leq i < 6$，把所有第 $i$ 位是 $0$ 的数 OR 起来，把所有第 $i$ 位是 $1$ 的数 OR 起来，取 AND，把所有 AND 结果取 OR。

但考虑「把所有第 $i$ 位是 $0$ 的数 OR 起来，把所有第 $i$ 位是 $1$ 的数 OR 起来」这一部分应当存在可以复用的信息。
具体地，考虑分治。假设当前分治的位的集合为 $S$，那么对每个 $i \in S$，我们求出了所有 $x$ 满足 $x$ 在位 $S$ 内与 $i$ 相等，在位 $S$ 外任取的所有数的 OR。每次将 $S$ 分治为大小 $x, y$ 的两部分，直接使用 $S$ 内的信息合并，代价是 $2^x(2^y-1) + 2^y(2^x - 1)$，每次尽量均分，代价恰好是 $215$ 可以通过。

ChatGPT 的做法感觉本质似乎也差不多，但需要对我们的过程做更详细的描述，然而我很懒，只想思考分治递归两个部分怎么刻画。  
所以这个题能够做到更好吗？

```cpp
int main() {
	int cnt = (2 << K);
	printf("%d\n", 342 - 128 + 1);
	auto or_gate = [&](int x, int y) -> int {
		printf("OR %d %d\n", x, y);
		return cnt++;
	};
	auto and_gate = [&](int x, int y) -> int {
		printf("AND %d %d\n", x, y);
		return cnt++;
	};
	vector<int> g(1 << K);
	for (int i = 0; i < (1 << K); ++i) 
		g[i] = or_gate(i * 2, i * 2 + 1);
	vector<int> res(K);
	auto solve = [&](auto &&self, int l, int r, const vector<int> &cur) -> void {
		if (l == r) return (void)(res[l] = and_gate(cur[0], cur[1]));
		int mid = (l + r) >> 1, sl = (1 << (mid - l + 1)), sr = (1 << (r - mid));
		vector<int> fl(sl), fr(sr);
		for (int s = 0; s < sl; ++s) {
			fl[s] = cur[s];
			for (int t = 1; t < sr; ++t) 
				fl[s] = or_gate(fl[s], cur[t * sl + s]);
		}
		for (int t = 0; t < sr; ++t) {
			fr[t] = cur[t * sl];
			for (int s = 1; s < sl; ++s) 
				fr[t] = or_gate(fr[t], cur[t * sl + s]);
		}
		self(self, l, mid, fl), self(self, mid + 1, r, fr);
	};
	solve(solve, 0, K - 1, g);
	int m = res[0];
	for (int i = 1; i < K; ++i) 
		m = or_gate(m, res[i]);
	return 0;
}
```
