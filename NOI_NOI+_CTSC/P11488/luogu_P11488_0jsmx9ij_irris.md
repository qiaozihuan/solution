> 模拟 / 线段树 / 均摊

这是一道大模拟题，本篇题解着重讲一下大体思路框架的构建，以及一些细节问题。

下文中可能用到的记号：$d_x$ 表示结点 $x$ 的深度。

### 加入方式

- 维护每个深度包含的结点数 $w_1\dots w_{10^{18}}$。
- `1` 操作相当于给 $[d_x + 1, d_x + l]$ 的深度$^\dagger$ 内的结点数 $w$ 进行区间加 $k$。
- 容易想到可以使用 **动态开点线段树** 完成，时空复杂度 $O(m\log n)$。

### 删除方式

一次 `2` 操作可能只删掉一个结点，也可能一下子剪去很多枝条，说明复杂度应该是均摊的。

每次 `2` 操作直接删去的 $x$ 直接对应了，一次 $(x, l, k)$ 操作里的一条链 **的一个区间 $\bm{[L, R]^\dagger}$**。事实上 $L = x$，而 $R$ 未必为这条枝条的尽头：如果这条链的后缀里有一个点 $x'$ 已经在之前的操作内被删除，则 $R < x'$ —— 不能重复删除相同的结点。

- 找到 $R$ 的方法：使用一个 `std::set<int> cut` 维护所有被操作 `2` 删去的 $x$，查询时对 $L$ 进行 `cut.lower_bound()` 即可。
- 为什么 $x'$ 一定是某次操作 `2` 删去的 $x$，而不是某个 $x''$ 子树内的节点？如果 $x''$ 和 $x'$ 在同一次被加入，那么显然 $x'$ 到 $x''$ 均被删去，则应该选择标号最小的 $x''$；否则，$x'$ 对应的 **整次被加入的所有 $\bm{l \cdot k}$ 个节点应当在同一个子树内被同时删去**，不符合题意。

在 $[L, R]$ 这条链之外，可能还有很多挂在某个 $L \leq u \leq R$ 节点上的子树。递归进行处理$^\ddagger$。我们可以用另一个 `std::set` 找到每个插入时挂在 $u$ 上的子树。

在处理一个整体 $(x, l, k)$ 时，不能直接简单撤销，因为 **同样有可能其中的某些子树已经被删除**。同样需要在 `std::set<int> cut` 中先找到所有被删除的点，然后将其拆分为若干个前缀和若干个区间，数量级是其中已经被删除的点 $x$ 个数，因此均摊复杂度同样正确。

此外，显然，在上述过程中每处理一个区间都需要在对应的动态开点线段树上进行对应的撤销。另外，建议先存放所有需要递归的 $[l, r]$ 再进行尾递归，否则 `std::set` 迭代器可能会失效。

### 实现细节

$\dagger$：考虑怎么定位一个结点 $y$ 的深度。我们可以将所有的操作 `1` 中的 $(x, l, k)$ 按照操作顺序存储，同时存放该次操作对应新加入的节点标号。每次查询时，二分出对应的 $(x, l, k)$，使得 $y$ 在本次操作中被加入。可以做到 $O(\log m)$。

**代码中的有关实现**：

```cpp
struct Insertion {
	ll st, depx, l, k;
	Insertion () {}
	Insertion (ll S, ll X = -1, ll L = -1, ll K = -1) : st(S), depx(X), l(L), k(K) {}
	const bool operator < (const Insertion &v) const { return st < v.st; }
	inline ll gid(ll a, ll b) { return st + a * l + b; }
	inline ll ga(ll x) { return (x - st) / l; }
	inline ll gb(ll x) { return (x - st) % l; }
	inline ll gdp(ll x) { return depx + (x - st) % l + 1; }
} ins[MAXQ]; int cntI = 0;
inline ll getDep(ll x) {
	return ins[std::upper_bound(ins + 1, ins + cntI + 1, Insertion(x)) - ins - 1].gdp(x);
}
```

```cpp
if (op == 1) {
	x = read<ll>(), l = read<ll>(), k = read<ll>();
	ins[++cntI] = Insertion(n + 1, getDep(x), l, k);
	modify(ins[cntI].depx + 1, ins[cntI].depx + l, k);
	st.insert(Dependency(x, cntI)), n += l * k;
}
```

$\ddagger$：给出与递归删除有关的代码细节，以供参考。其实想清楚了之后，大概可以在 10min 内解决，代码并不复杂。

```cpp
struct Dependency {
	ll x; int id;
	Dependency () {}
	Dependency (ll X, int I = -1) : x(X), id(I) {}
	const bool operator < (const Dependency &k) const {
		return x == k.x ? id < k.id : x < k.x;
	}
}; std::set<Dependency> st;

std::set<ll> cut;
void destroy(ll l, ll r) {
	auto n = st.lower_bound(Dependency(l));
	if (n == st.end() || (*n).x > r) return;
	std::vector<std::pair<ll, ll>> vec;
	while (n != st.end() && (*n).x <= r) {
		int u = (*n).id;
		auto it = cut.lower_bound(ins[u].st);
		ll up = ins[u].st + ins[u].k * ins[u].l - 1, lst = -1;
		while (it != cut.end() && (*it) <= up) {
			ll now = ins[u].ga(*it), id = ins[u].gb(*it);
			if (now == lst) { it = cut.erase(it); continue; }
			if (now - lst - 1 != 0) {
				vec.emplace_back(ins[u].gid(lst + 1, 0), ins[u].gid(now, -1));
				modify(ins[u].depx + 1, ins[u].depx + ins[u].l, -(now - lst - 1));
			}
			if (id != 0) {
				vec.emplace_back(ins[u].gid(now, 1), ins[u].gid(now, id - 1));
				modify(ins[u].depx + 1, ins[u].depx + id, -1ll);
			}
			lst = now, it = cut.erase(it);
		}
		if (lst != ins[u].k - 1) {
			vec.emplace_back(ins[u].gid(lst + 1, 0), ins[u].gid(ins[u].k + 1, -1));
			modify(ins[u].depx + 1, ins[u].depx + ins[u].l, -(ins[u].k - lst - 1));
		}
		n = st.erase(n);
	}
	for (auto [L, R] : vec) destroy(L, R);
}
```

```cpp
if (op == 2) {
	x = read<ll>();
	int p = std::upper_bound(ins + 1, ins + cntI + 1, Insertion(x)) - ins - 1;
	ll pl = x, pr = ins[p].gid(ins[p].ga(pl) + 1, -1);
	auto it = cut.lower_bound(pl);
	if (it != cut.end() && (*it) <= pr) pr = *it - 1;
	modify(getDep(pl), getDep(pr), -1);
	destroy(pl, pr), cut.insert(x);
}
```
