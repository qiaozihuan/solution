[Comet OJ - Contest #14 D](https://www.cometoj.com/contest/73/problem/D?problem_id=4120) /cf。

直观的看这个题似乎特别不好处理。

不妨从贡献的角度看这个题，把「经过操作序列上 $[x,y]$ 的操作后形成的最终序列上每个位置的和」给拆成「每个时间点对最终序列的贡献的和」。

这会产生两个性质：

1. 某个时间产生的贡献会随着时间的流逝逐渐消失，换句话说，时间点 $i$ 产生的贡献是不增的。
2. 时间点 $i$ 的贡献是无后效性的，他不会受到前面的时间的影响，他只会被后面的时间所影响，这样就意味着执行了 $[1,y]$ 操作和执行了 $[x,y]$ 操作后，时间点 $x$ 的贡献一致。

现在容易想到建系，横轴为操作序列维，纵轴为时间维，然后辅助维护一个执行完 $[1,y]$ 操作的 $c$ 数组。

考虑扫描线在横轴上跑，线上维护每个时间点对当前 $c$ 数组的贡献，然后查询就是线上的一个区间和。

现在考虑扫描线右移会发生什么，假使遇到了操作 $(l',r',v')$，则此时对 $c$ 数组进行操作就是 $c_i\gets v'\quad(i\in [l',r'])$，在增量的视角中就是 $c_i$ 增加了 $v'-c_i$，然后在线上减少那部分时间点的贡献，最后增加当前时间点的贡献。显然，线上一个树状数组就够了。

由于在我们给 $c$ 数组赋值的时候是一个颜色段均摊，所以时间复杂度还是 $O((n+m)\log n)$。

这里只放出了部分关键代码，剩下没放出来的东西全是板子 qwq：

```cpp
struct node{
	int l, r;
	mutable int col;
	inline bool operator < (const node &oth) const {
		return l < oth.l;
	}
};

set<node> tree;

auto split(int pos) {
	auto it = tree.lower_bound({pos, 0, 0});
	if(it != tree.end() && it->l == pos)
		return it;
	--it;
	int l = it->l;
	int r = it->r;
	int col = it->col;
	tree.erase(it);
	tree.insert({l, pos - 1, col});
	return tree.insert({pos, r, col}).first;
}

struct opt{
	int l, r, v;
};
opt opts[MAX_SIZE];

auto assign(int l, int r, int val) {
	auto end = split(r + 1);
	auto begin = split(l);
	for(auto iter = begin; iter != end; ++iter) {
		int &col = iter->col;
		int len = iter->r - iter->l + 1;
		if(col)
			add(col, -len * opts[col].v);
	}
	add(val, (r - l + 1) * opts[val].v);
	tree.erase(begin, end);
	tree.insert({l, r, val});
}

vector<pii> lines[MAX_SIZE];
int ans[MAX_SIZE];

void solve() {
	read(n, m, q);
	fore(i, 1, n) {
		read(opts[i].l, opts[i].r, opts[i].v);
	}
	tree.insert({1, m, 0});
	fore(i, 1, q) {
		int l, r;
		read(l, r);
		lines[r].push_back({l, i});
	}
	fore(i, 1, n) {
		assign(opts[i].l, opts[i].r, i);
		stlfore(e, lines[i]) {
			ans[e.y] = ask(e.x);
		}
	}
	fore(i, 1, q) {
		write(ans[i], '\n');
	}
}
```
