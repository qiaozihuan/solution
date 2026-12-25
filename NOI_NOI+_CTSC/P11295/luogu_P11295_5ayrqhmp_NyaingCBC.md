## 思路分析

对于每一个颜色，我们总是取深度最浅的作为代表元素，考虑能不能算出这个点能覆盖到哪些询问。

具体的来说，一个点能覆盖到的最靠右的询问就是他的子树下的第 $b_i$ 个询问。

这个看似可以用线段树合并去维护，实际上因为异常大的询问个数会导致 RE/MLE，比如[这个提交记录](https://www.luogu.com.cn/record/220330222)。

因此我们换一个思路：先用 dfs 序将问题转换为序列问题，然后用主席树去维护一下。其实这样确实是可行的。

具体的来说，我们进行两次 dfs。第一次标记每一个点的进出 dfs 序的位置，同时将询问添加到每一个点的线段树节点上。

第二次记录当前颜色的最靠下的出现位置，线段树二分求出能覆盖到的最靠右的询问，左端点设为父亲的右端点 $+1$。

处理完后，我们将每一次的修改位置标记到对应的询问上。

最后在处理询问的时候，我们先将这个点对应的修改的位置的子树的值修改掉，然后再查询。因为我们使用了 dfs 序，所以说一个子树在序列上也是连续的，可以用树状数组维护。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
struct IO {
#define mxsz (1 << 21)
	char buf[mxsz], * p1, * p2;
	char pbuf[mxsz], * pp;
	IO() : p1(buf), p2(buf), pp(pbuf) {}
	~IO() { fwrite(pbuf, 1, pp - pbuf, stdout); }
	inline char gc() {
		if (p1 == p2) p2 = (p1 = buf) + fread(buf, 1, mxsz, stdin);
		return p1 == p2 ? ' ' : *p1++;
	}
#ifndef sipt
	inline int read() {
		int r = 0; char c = gc(); while (c < '0' || c>'9') c = gc();
		while (c >= '0' && c <= '9') r = r * 10 + (c ^ 48), c = gc();
		return r;
	}
#else
	inline int read() {
		int r = 0; char c = gc(); bool rev = 0;
		while (c < '0' || c>'9') rev |= (c == '-'), c = gc();
		while (c >= '0' && c <= '9') r = r * 10 + (c ^ 48), c = gc();
		return rev ? ~r + 1 : r;
	}
#endif
	inline void push(const char& c) {
		if (pp - pbuf == mxsz) fwrite(pbuf, 1, mxsz, stdout), pp = pbuf;
		*pp++ = c;
	}
	inline void write(int x) {
		static char sta[22]; int top = 0;
		do sta[top++] = x % 10, x /= 10; while (x);
		while (top) push(sta[--top] ^ 48);
	}
	inline void write(int x, char opc) {
#ifdef sopt
		if (x < 0) push('-'), x = ~x + 1;
#endif
		write(x), push(opc);
	}
} io;
vector<int>son[200005], q[200005], cz[2000005];
int n, m, c[200005], t[200005], lp[200005], rp[200005], ap, p[2000005];
struct seg_tree {
	struct node { int ls, rs, v; }re[2000005 * 32]; int sc;
	inline void ins(int cp, int l, int r, int& p) {
		re[++sc] = re[p]; p = sc; if (re[p].v++, l == r) return;
		int mid = l + r >> 1;
		if (cp <= mid) ins(cp, l, mid, re[p].ls);
		else ins(cp, mid + 1, r, re[p].rs);
	}
	inline int que(int k, int l, int r, int lp, int rp) {
		if (l == r) return l;
		int lk = re[re[rp].ls].v - re[re[lp].ls].v, mid = l + r >> 1;
		if (k <= lk) return que(k, l, mid, re[lp].ls, re[rp].ls);
		return que(k - lk, mid + 1, r, re[lp].rs, re[rp].rs);
	}
}sgt;
int id[200005], rt[200005], cp[200005], fr[200005], fl[200005];
inline void dft(int p, int f) {
	lp[p] = ++ap; id[ap] = p; rt[p] = rt[id[ap - 1]];
	for (int j : q[p]) sgt.ins(j, 0, m, rt[p]);
	for (int sp : son[p]) if (sp != f) dft(sp, p);
	rp[p] = ap;
}
inline void get(int p, int f) {
	fr[p] = sgt.que(c[p], 0, m, rt[id[lp[p] - 1]], rt[id[rp[p]]]);
	fl[p] = max(fr[cp[t[p]]] + 1, fl[cp[t[p]]]);
	if (fl[p] <= fr[p])
		cz[fl[p]].emplace_back(p),
		cz[fr[p] + 1].emplace_back(-p);
	int np = p; swap(np, cp[t[p]]);
	for (int sp : son[p]) if (sp != f) get(sp, p);
	swap(np, cp[t[p]]);
}
struct tree_array {
	int v[200005];
	inline static constexpr int lb(const int& p) { return p & ~p + 1; }
	inline void ins(int p, int t) {
		do v[p] += t; while ((p += lb(p)) <= n);
	}
	inline int que(int p) {
		int t = 0; do t += v[p]; while (p -= lb(p)); return t;
	}
}ta;
signed main() {
	ios::sync_with_stdio(0);
	n = io.read(); m = io.read();
	for (int i = 1; i <= n; ++i) c[i] = io.read();
	for (int i = 1; i <= n; ++i) t[i] = io.read();
	for (int i = 1; i <= m; ++i)
		q[p[i] = io.read()].emplace_back(i);
	for (int i = 1, l, r; i != n; ++i)
		l = io.read(), r = io.read(),
		son[l].emplace_back(r),
		son[r].emplace_back(l);
	dft(1, 0); get(1, 0);
	for (int i = 1; i <= m; ++i) {
		for (int j : cz[i])
			if (j > 0) ta.ins(lp[j], 1), ta.ins(rp[j] + 1, -1);
			else ta.ins(lp[-j], -1), ta.ins(rp[-j] + 1, 1);
		io.write(ta.que(lp[p[i]]), ' ');
	}
}
```
