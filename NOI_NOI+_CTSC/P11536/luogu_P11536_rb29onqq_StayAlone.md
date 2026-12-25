下文中对“线段”和“区间”不作区分。

查询区间 $[s, e]$ 时，显然会选择所有 $l_i\geq s\land r_i\leq e$ 的线段，只需判断它们是否填满区间。

显然离线，将给定区间和查询区间均按照右端点排序，只插入 $r_i\leq e$ 的区间，这样第二个条件就消掉了。

考虑在线段树上，第 $x$ 个叶子结点维护：使用 $l_i\geq x$ 的区间，最远能“紧凑地”拼到什么哪个位置，记为 $rpos_x$。即，$rpos_x$ 是最大的 $p$，满足 $[x, p]$ 被所选区间的并包含。

查询时，单点查 $rpos$ 即可。考虑区间修改。

插入线段 $[l, r]$，则是对 $x\in [1, l]$，且 $rpos_x\geq l - 1$ 的位置，做 $rpos_x\gets r$。乍一看很难做，但我们惊奇地发现，直接做懒标记就是可以合并的！

具体地，设懒标记 $|l, r|$ 表示，对区间内 $rpos_x\geq l - 1$ 的位置，做 $rpos_x\gets r$。

假设现有标记 $|l_1, r_1|$，要添加标记 $|l_2,r_2|$，考虑合并标记。注意，由于前面离线排序的存在，始终有 $r_2\geq r_1$。

- 若 $r_1\geq l_2 - 1$，分讨一下发现新标记就是 $|\min\{l_1, l_2\}, r_2|$。
- 否则，不更新标记。原因是由于标记 $|l_1,r_1|$ 的存在，区间中 $rpos_x\leq r_1$，那么此刻 $|l_2,r_2|$ 标记就不可能有效；又因为新的 $r_q\geq r_2$，不会存在需要 $|l_2,r_2|$ 为“桥梁”连接的标记。

时间复杂度 $\mathcal O(n+(m+q)\log n)$，简单操作一下应该能去掉 $n$。

[AC record](https://www.luogu.com.cn/record/197489166)

```cpp
int n, m, q, ans[MAXN];
vector <pii> seg;

struct node {
	int l, r, id;
	
	il bool operator < (const node &p) const {
		return r < p.r;
	}
} a[MAXN];

il pii operator + (pii &x, pii &y) {
	if (x.snd >= y.fst - 1) return mp(min(x.fst, y.fst), y.snd);
	return x;
}

il void operator += (pii &x, pii &y) {
	x = x + y;
}

struct setr {
	pii tag[MAXN << 2];
	
	il void pushdown(int x) {
		tag[ls(x)] += tag[x]; tag[rs(x)] += tag[x];
		tag[x] = {inf, inf};
	}
	
	il void build(int x, int l, int r) {
		tag[x] = {inf, inf};
		if (l == r) return tag[x] = {l - 1, l - 1}, void();
		int mid = l + r >> 1;
		build(ls(x), l, mid); build(rs(x), mid + 1, r);
	}
	
	il void upd(int x, int l, int r, int ql, int qr, pii tg) {
		if (l > qr || r < ql) return;
		if (l >= ql && r <= qr) return tag[x] += tg, void();
		int mid = l + r >> 1; pushdown(x);
		upd(ls(x), l, mid, ql, qr, tg); upd(rs(x), mid + 1, r, ql, qr, tg);
	}
	
	il int query(int x, int l, int r, int k) {
		if (l == r) return tag[x].snd;
		int mid = l + r >> 1; pushdown(x);
		return k <= mid ? query(ls(x), l, mid, k) : query(rs(x), mid + 1, r, k);
	}
} T;

int main() {
	read(n, m, q); int l, r;
	while (m--) read(l, r), seg.eb(l, r);
	sort(begin(seg), end(seg), [&](const pii &x, const pii &y) {return x.snd > y.snd;});
	rep1(i, 1, q) read(a[i].l, a[i].r), a[i].id = i;
	sort(a + 1, a + 1 + q); T.build(1, 1, n);
	rep1(i, 1, q) {
		while (seg.size() && seg.back().snd <= a[i].r) {
			auto [l, r] = seg.back(); seg.pop_back();
			T.upd(1, 1, n, 1, l, {l, r});
		} ans[a[i].id] = T.query(1, 1, n, a[i].l) >= a[i].r;
	}
	rep1(i, 1, q) puts(ans[i] ? "YES" : "NO");
	return 0;
}
```
