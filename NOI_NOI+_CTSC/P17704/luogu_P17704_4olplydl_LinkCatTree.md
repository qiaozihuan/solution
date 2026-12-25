为啥 I 过的比 F 多？

以下为完全不动脑子做法。

看见多个字符串和前缀匹配，自动想到建 Trie 树；我们考虑一个字符串 $s_i$ 对于一个前缀串 $q$ 的贡献，当且仅当 $s_i$ 在 $q$ 的子树内且坐标 $i$ 在询问范围内。

我们考虑 dfs 整棵 Trie 树，发现所有 $s_i$ 按 dfs 序排列后“在 $q$ 子树内”这一限制转化为一段连续区间。于是我们需要一个数据结构：

1. 询问 dfs 序在某个区间中在 $[l, r]$ 范围内的坐标数；

2. 交换某两个 dfs 序对应的坐标。

无脑树套树即可。时间复杂度 $\mathcal {O} (n \log ^ 2 n)$。

于是被大神 [hack](https://www.luogu.com.cn/ticket/QWTG880706) 了……

思考一下发现线段树套线段树无论空间上还是时间上常数都不太优秀。

所以我们考虑树状数组套树状数组，预先处理出可能树状数组中可能存在的下标即可。

```cpp
%:include <bits/stdc++.h>
using namespace std;

# define il inline

bool mem_st;

using i64 = long long;
using u32 = unsigned int;
using u64 = unsigned long long;

static FastIO io;

constexpr int N = 2e5 + 5;

int n, m, p [N], q [N];

char str [N];

namespace trie {

	int ch [N][26];
	bool tag [N];
	int cnt = 1;

	il int insert (char *str) {
		const int len = strlen (str + 1);
		int now = 1;
		for (int i = 1; i <= len; i++) {
			const int dir = str [i] - 'a';
			if (ch [now][dir] == 0) {
				ch [now][dir] = ++cnt;
			}
			now = ch [now][dir];
		}
		tag [now] = 1;
		return now;
	}

	il int walk (char *str, int l) {
		int now = 1;
		for (int i = 1; i <= l; i++) {
			const int dir = str [i] - 'a';
			now = ch [now][dir];
			if (now == 0) {
				break ;
			}
		}
		return now;
	}
}

int ql [N], qr [N], tim = 1;

void dfs (int u) {
	ql [u] = tim;
	if (trie :: tag [u]) {
		++tim;
	}
	for (int i = 0; i < 26; i++) {
		if (trie :: ch [u][i]) {
			dfs (trie :: ch [u][i]);
		}
	}
	qr [u] = tim - 1;
}

struct Oper {
	int type;
	int u, v;    // type 1
	int p, l, r; // type 2
} ops [N];

vector <int> bit_ids [N];
vector <int> bit [N];

il void add_ids (int p, int id) {
	for (; p <= tim; p += p & -p) {
		bit_ids [p].emplace_back (id);
	}
}

il void update (int p, int id, int v) {

	for (; p <= tim; p += p & -p) {

		const auto &ve = bit_ids [p];
		int idx = lower_bound (ve.begin (), ve.end (), id) - ve.begin () + 1;

		auto &b = bit [p];
		for (int j = idx; j < (int) b.size (); j += j & -j) {
			b [j] += v;
		}
	}
}

il int query (int p, int l, int r) {

	int res = 0;
	for (; p; p -= p & -p) {

		const auto &ve = bit_ids [p];
		int vl = lower_bound (ve.begin (), ve.end (), l) - ve.begin () + 1;
		int vr = upper_bound (ve.begin (), ve.end (), r) - ve.begin ();
		
		if (vl <= vr) {
			const auto &b = bit [p];
			int sum_r = 0, sum_l = 0;
			for (int j = vr; j; j -= j & -j)
				sum_r += b [j];
			for (int j = vl - 1; j; j -= j & -j)
				sum_l += b [j];
			res += sum_r - sum_l;
		}
	}
	
	return res;
}

int main ( /* QAQ */ ) {

	# ifndef ONLINE_JUDGE

	freopen ("tmp.in", "r", stdin);
	freopen ("tmp.out", "w", stdout);

	# endif

	io.read (n), io.read (m);

	for (int i = 1; i <= n; i++) {
		char *tp = str + 1;
		for (; io.read (*tp), !isalpha (*tp); ) ;
		for (; io.read (*++tp), isalpha (*tp); ) ;
		*tp = 0, p [i] = trie :: insert (str);
	}

	dfs (1);

	for (int i = 1; i <= m; i++) {
		int opt;
		io.read (opt);
		
		if (opt == 1) {
			int u, v;
			io.read (u), io.read (v);
			ops [i] = { 1, u, v, 0, 0, 0 };
		}
		else {
			char *tp = str + 1;
			for (; io.read (*tp), !isalpha (*tp); ) ;
			for (; io.read (*++tp), isalpha (*tp); ) ;
			*tp = 0;

			int k, l, r;
			io.read (k), io.read (l), io.read (r);
			const int loc = trie :: walk (str, k);
			ops [i] = { 2, 0, 0, loc, l, r };
		}
	}

	memcpy (q + 1, p + 1, n * sizeof (int));

	for (int i = 1; i <= n; i++) {
		add_ids (ql [q [i]], i);
	}

	for (int i = 1; i <= m; i++) {
		if (ops [i].type == 1) {
			const int u = ops [i].u, v = ops [i].v;
			swap (q [u], q [v]);
			add_ids (ql [q [u]], u);
			add_ids (ql [q [v]], v);
		}
	}

	for (int i = 1; i <= tim; i++) {
		auto &v = bit_ids [i];
		sort (v.begin (), v.end ());
		v.erase (unique (v.begin (), v.end ()), v.end ());
		bit [i].assign (v.size () + 1, 0);
	}

	for (int i = 1; i <= n; i++) {
		update (ql [p [i]], i, 1);
	}

	for (int i = 1; i <= m; i++) {
		if (ops [i].type == 1) {
			const int u = ops [i].u, v = ops [i].v;
			update (ql [p [u]], u, -1);
			update (ql [p [v]], v, -1);
			swap (p [u], p [v]);
			update (ql [p [u]], u, 1);
			update (ql [p [v]], v, 1);
		}
		else {
			const int p = ops [i].p;
			if (!p) {
				io.write ("0\n");
			}
			else {
				const int l = ops [i].l, r = ops [i].r;
				const int ans = query (qr [p], l, r) - query (ql [p] - 1, l, r);
				io.write (ans), io.nl ();
			}
		}
	}

	return 0;
}
```
