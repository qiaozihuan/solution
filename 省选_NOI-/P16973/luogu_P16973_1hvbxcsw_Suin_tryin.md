### +[P16973](https://www.luogu.com.cn/problem/P16973) [NWERC 2017] 升序照片 / Ascending Photo 

> 给你一个长为 $n$ 的数组 $A$，你需要将数组分成几个块，对块排序，使得 $A$ 最终满足单调不降。求最少块数。
>
> $1 \le n \le 10^6$，$1 \le A_i \le 2\cdot 10^9$，3s，512M

正难则反，考虑每个数作为一个块，合并尽可能多的块。

离散化，记排序后的数组为 $A'$。

首先 $A_i=A_{i+1}$ 显然可以合并，因此可以预先合并起来。在排序后的数组里 $A'_i=A'_{i+1}$ 的部分两两不相邻，不能合并。

那么只应当考虑 $A'_i+1=A'_{i+1}$ 的部分。记 $i$ 在原数组里的下标是 $p$，如果 $A_p+1=A_{p+1}$，可以把 $A_{p+1}$ 放到 $A'_{i+1}$，那么可以合并。

---

- $O(n)$ 转移

直接按照下标做有点麻烦，因为没有考虑完 $A_i =x$ 的全部情况。

对 $A_i$ 扫描线，记 $f_i$ 为 $A_i+1=A_{i+1}$ 时可以合并的最大块数。

假设当前考虑到了值为 $x$，可以考虑直接转移 $1 \sim x-1$ 时 $f_i$ 最大值。

但是如果出现了最大值在位置 $i-1$，当前考虑位置 $i$ 的时候，会出现 $A_{i-1}A_{i}A_{i+1}$ 的情况，此时如果 $x$ 只出现了一次是合法的，否则必须断开一处，因此转移次大值。
::::info[code]
```cpp
void solve() {
	cin >> n;
	for (int i = 1; i <= n; i ++) {
		cin >> h[i]; lsh[i] = h[i];
	}
	sort(lsh + 1, lsh + n + 1);
	m = unique(lsh + 1, lsh + n + 1) - lsh - 1;
	for (int i = 1; i <= n; i ++) {
		h[i] = lower_bound(lsh + 1, lsh + m + 1, h[i]) - lsh;
	}
	for (int i = 1; i <= n; i ++) {
		if (h[i] != h[i + 1]) v[h[i]].pb(i), cnt ++;
	}
	for (int i = 1; i <= n; i ++) {
		if (h[i] + 1 == h[i + 1]) f[i] = 1;
		else f[i] = 0;
	}
	int mx = 0, id = -1, mx2 = -1;
	for (int i = 2; i <= m; i ++) {
		for (auto x : v[i - 1]) {
			if (h[x] + 1 != h[x + 1]) continue;
			if (f[x] > mx) mx2 = mx, mx = f[x], id = x;
			else mx2 = max(mx2, f[x]);
		}
		for (auto x : v[i]) {
			// cout << x << " ";
			if (h[x] + 1 != h[x + 1]) continue;
			if (id == x - 1 && v[i].size() > 1) f[x] = mx2 + 1;
			else f[x] = mx + 1;
		}
		// cout << '\n';
	}
	// for (int i = 1; i <= n; i ++) cout << f[i] << " ";
	// cout << '\n';
	for (int i = 1; i <= n; i ++) res = max(res, f[i]);
	cout << cnt - res - 1 << '\n';
}

```
::::
----

- $O(n \log n)$ 转移

写一下官解思路。

倒着扫描线，设 $f_p$ 以 $p$ 开头的最大合并数量。

若 $A_p$ 出现一次，则 $f_p = \max \limits_{A_q = A_p + 1} f_q + [q = p+1]$。

若 $A_p$ 出现多次，则 $f_p = \max \limits_{A_q = A_p +1} f_q + [q\neq p+1\land A_p =A_{q-1}]$。

我们维护所有 $A_q = A_{p}+1$ 的位置，每次相当于做一个单点修改，全局 $\max$，`multiset` 维护做到 $O(n\log n)$ 的转移。
