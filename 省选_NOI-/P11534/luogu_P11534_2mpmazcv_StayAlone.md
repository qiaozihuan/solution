简单题。

考虑一次询问怎么做。对于每台机器，维护其最后一次启动的时间。则修改形如区间赋值成公差为 $1$ 的等差数列。

用 ODT 维护，修改 $[l, r]$ 时，暴力检查修改前 $[l, r]$ 内的每段等差数列（由于公差相同，首项的差就是每一项的差），判断差是否大于 $s$ 累加答案即可。考虑颜色段均摊，总线段数量 $\mathcal O(m)$，每次暴力都会减少一个线段，复杂度就对了。

那么多次询问显然离线。按照 $s$ 降序，检查的机器数量始终不降。先做一次上面的暴力，不同之处在于记录等差数列每次修改与修改前的差，很好判断这些等差数列何时贡献答案。

时间复杂度 $\mathcal O(m\log m+q\log q)$。

[AC record](https://www.luogu.com.cn/record/197489078)

```cpp
int n, m, q; ll ans, opt[MAXN];
vector <pll> now, qur;

struct node {
	int l, r;
	mutable ll v;
	
	il bool operator < (const node &p) const {
		return l < p.l;
	}
};
set <node> odt;

il auto split(int x) {
	if (x > n) return odt.end();
	auto it = --odt.upper_bound(node{x, -1, -1});
	if (it -> l == x) return it;
	int l = it -> l, r = it -> r; ll v = it -> v;
	odt.erase(it); odt.insert(node{l, x - 1, v});
	return odt.insert(node{x, r, v + (x - l)}).fst;
}

il void upd(int l, int r, ll x) {
	auto itr = split(r + 1), itl = split(l); ll g = x;
	for (auto it = itl; it != itr; ++it) {
		auto [l, r, v] = *it;
		now.eb(g - v, r - l + 1); g += r - l + 1;
	} odt.erase(itl, itr); odt.insert(node{l, r, x});
}

int main() {
	read(n, m, q); odt.insert({1, n, 10000000000000});
	int l, r; ll sum = 1;
	while (m--) read(l, r), upd(l, r, sum), sum += r - l + 1;
	rep1(i, 1, q) read(sum), qur.eb(sum, i);
	sort(begin(qur), end(qur), greater<>());
	sort(begin(now), end(now));
	for (auto [v, id] : qur) {
		while (now.size() && now.back().fst > v) ans += now.back().snd, now.pop_back();
		opt[id] = ans;
	}
	rep1(i, 1, q) printf("%lld ", opt[i]);
	return 0;
}
```
