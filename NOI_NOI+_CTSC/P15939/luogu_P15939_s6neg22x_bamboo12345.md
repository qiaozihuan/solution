年纪大了，啥都写不明白，怎么写个这么个小破题用了两百年。

题意：给出一个序列 $a_1,a_2,\cdots a_n$ 和一个参数 $K$。序列由 $a_1$ 个 $1$，$a_2$ 个 $-1$，$a_3$ 个 $1$，这样依次递推生成。

多次询问 $[l,r]$，代表考虑序列 $[\sum\limits _{i=1}^{l-1}a_i+1,\sum\limits_{i=1}^ra_i]$，要求将其划分成若干个子区间且使得满足子区间之和 $\ge K$ 的个数最多，求这个个数。$n,q\le 5\times 10^5$。

做法：

首先可以很简单地写出 $O(nq)$ 暴力：记目前剩下和为 $s$，对于 $i$ 为奇数，$s$ 加上 $a_i$，然后令答案加上 $\lfloor\frac{s}{K}\rfloor$，令 $s\to s\bmod L$；若为偶数，令 $s$ 减去 $a_i$，然后对 $0$ 取 $\max$。显然这个贪心是正确的。

然后发现这个东西都是从前往后做的，所以我们很自然地离线然后把序列从前往后扫计算答案，在 $l$ 处加入，$r$ 处记录答案。

我们对 $i$ 是奇数和偶数分开做。如果是奇数，那么先让答案都加上 $\lfloor\frac{a_i}{K}\rfloor$，然后考虑对于目前 $s\ge K-a_i\bmod K$ 的元素他会额外有一的贡献，然后让所有的 $s$ 都加上 $a_i$，超出的减回来，发现这个很好的一点是其实等于区间移位；对于偶数，$\le a_i$ 的全部变成 $0$，其他的做减法。

这个东西需要我们支持加入一个元素，区间移位，整体减法加法的东西，可以用平衡树维护。

具体点说，我们可以在区间开头加入点 $i$，然后奇数的时候，我们整体加上 $\lfloor\frac{a_i}{K}\rfloor$，然后把下标加上 $a_i$，把下标 $\ge K$ 的这部分 split 出来然后下标减 $K$ 扔到开头；偶数位置直接把 $\le a_i$ 的下标赋值为 $0$，其他的做减法。只需要维护一个答案加法 tag，一个下标赋值 tag，一个下标加法 tag 就可以轻松维护。

计算答案的时候在 $r$ 处计算询问，直接暴力在平衡树上遍历祖先 pushdown，把答案都传下来即可，因为树高高度有保证所以是对的。

代码：

```
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int maxn = 5e5 + 5;
int n, q, k, a[maxn];
vector<int> add[maxn], ers[maxn];
mt19937 rnd(time(0));
struct node {
	int l, r, fa, sz, del;
	int tagv, val;
	int tagad, tagto, k;
	node() {
		l = r = fa = sz = del = tagv = val = tagad = k = 0, tagto = -1;
	}
	node(int V) {
		l = r = fa = 0, sz = 1, del = rnd(), tagv = val = tagad = k = 0, tagto = -1;
	}
} ;
struct Treap {
	node tr[maxn]; int tot, rt;
	void pushup(int t) {
		tr[t].sz = tr[tr[t].l].sz + tr[tr[t].r].sz + 1;
		tr[tr[t].l].fa = t, tr[tr[t].r].fa = t;
	}
	void addtag(int t, int val1, int val2, int val3) {
		if(!t)
			return ;
		tr[t].val += val1, tr[t].k = (val2 == -1 ? tr[t].k : val2) + val3;
		tr[t].tagv += val1, tr[t].tagad = (val2 == -1 ? tr[t].tagad : 0) + val3, tr[t].tagto = (val2 == -1 ? tr[t].tagto : val2);
	}
	void pushdown(int t) {
		addtag(tr[t].l, tr[t].tagv, tr[t].tagto, tr[t].tagad);
		addtag(tr[t].r, tr[t].tagv, tr[t].tagto, tr[t].tagad);
		tr[t].tagv = tr[t].tagad = 0, tr[t].tagto = -1;
	}
	void upd(int p) {
		if(tr[p].fa)
			upd(tr[p].fa);
		pushdown(p);
	}
	void split(int p, int &l, int &r, int k) {
		if(!p) {
			l = r = 0;
			return ;
		}
		pushdown(p);
		if(tr[p].k <= k)	
			l = p, split(tr[p].r, tr[l].r, r, k);
		else
			r = p, split(tr[p].l, l, tr[r].l, k);
		pushup(p);
	}
	int mrg(int l, int r) {
		if(!l || !r)
			return l + r;
		int p;
		pushdown(l), pushdown(r);
		if(tr[l].del < tr[r].del)
			p = l, tr[p].r = mrg(tr[l].r, r);
		else
			p = r, tr[p].l = mrg(l, tr[r].l);
		pushup(p);
		return p;
	}
	int query(int p) {
		upd(p);
		return tr[p].val;
	}
} tree;
int ans[maxn], l[maxn], r[maxn];
signed main() {
	cin >> n >> q >> k;
	for (int i = 1; i <= n; i++)
		cin >> a[i];
	for (int i = 1; i <= q; i++)
		cin >> l[i] >> r[i], tree.tr[i] = node(1),
		add[l[i]].push_back(i),
		ers[r[i]].push_back(i);
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j < add[i].size(); j++)
			tree.rt = tree.mrg(add[i][j], tree.rt);
	//	cout << tree.tr[1].l << " " << tree.tr[1].r << " " << tree.tr[2].l << " " << tree.tr[2].r << endl;
		if(i & 1) {
			tree.addtag(tree.rt, a[i] / k, -1, 0);
			// 额外多 a[i] % k，需要 k - a[i] % k
			int lx, rx; tree.split(tree.rt, lx, rx, k - a[i] % k - 1);
			tree.addtag(rx, 1, -1, 0);
			tree.addtag(rx, 0, -1, a[i] % k - k);
			tree.addtag(lx, 0, -1, a[i] % k);
			tree.rt = tree.mrg(rx, lx);
		}
		else {
			int lx, rx;
			tree.split(tree.rt, lx, rx, a[i]);
	//		cout << lx << "debug " << rx << endl;
			tree.addtag(lx, 0, 0, 0);
			tree.addtag(rx, 0, -1, -a[i]);
			tree.rt = tree.mrg(lx, rx);
		}
		for (int j = 0; j < ers[i].size(); j++)
			ans[ers[i][j]] = tree.query(ers[i][j]);
//		cout << i << " " << tree.query(1) << endl;
//		cout << tree.tr[1].k << endl;
	}
	for (int i = 1; i <= q; i++)
		cout << ans[i] << endl;
	return 0;
}
/*
5 3 3
6 3 2 1 4
1 5
2 4
3 5
*/
```
