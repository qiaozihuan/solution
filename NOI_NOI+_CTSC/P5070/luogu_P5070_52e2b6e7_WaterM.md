挑战最没有细节写法。

首先要读对题目。

首先这个极长看着就要讨论一堆东西，考虑去掉。

设 $f_i$ 表示长为 $i$ 的极长连续段个数，$g_i$ 表示长为 $i$ 的连续段个数。

那么有 $g_i=\sum_{j\ge i}f_j(j-i+1)$，不难得到 $f_i=g_i+g_{i+2}-2g_{i+1}$。

考虑计算 $g$。考虑扫描线。从左往右扫描 $r$。

记 $k=10$。

加入一个右端点的贡献，可以考虑 $O(k^2)$ 地枚举包含 $a_i$ 的值域段，那么会多贡献到，这个值域段中，每个值的 last occurence 的 min。区间加法即可。注意要求这个 min 要大于 $a_i$ 的 last occurence。

查询单点计算 $g$，再算答案是简单的。

一开始我认为这个东西是 $O(nk^2\log n)$。

但是毛估估一下，可能是，对于一个长度为 $k$ 的段，我平均需要 $k$ 个数才能带来 $1$ 的新贡献。所以可能是 $O(nk\log n+nk^2)$ 的。跑得不慢。

代码非常没有细节。

:::info[code]
```cpp
void WaterM() {
	cin >> n >> m;
	upw(i, 1, n) scanf("%d", &a[i]), a[i] += 15;
	upw(i, 1, m) {
		int l, r; scanf("%d%d", &l, &r);
		vec[r].emplace_back(l, i);
	}
	
	upw(i, 1, n) {
		int last = t[a[i]];
		t[a[i]] = i;
		upw(j, a[i] - 11, a[i]) {
			int mn = inf;
			upw(k, j, j + 11) {
				vmin(mn, t[k]);
				if(k >= a[i] && mn > last) {
					tr[k - j + 1].add(last + 1, 1);
					tr[k - j + 1].add(mn + 1, -1);
				}
			}
		}
		for(auto [l, id] : vec[i]) {
			upw(len, 1, 12) g[len] = tr[len].query(l);
			upw(len, 1, 10) res[id][len] = g[len] + g[len + 2] - 2 * g[len + 1];
		}
	}
	upw(i, 1, m) {
		upw(j, 1, 10) printf("%d", res[i][j] % 10);
		puts("");
	}
}
```
:::
