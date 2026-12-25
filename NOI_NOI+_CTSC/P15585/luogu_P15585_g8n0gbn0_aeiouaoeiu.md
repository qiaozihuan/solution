考虑如何判断一个序列合法。考察 $A$ 的最小值 $x$，经过若干次操作后，必然有至少一个 $A_i$ 依然等于 $x$，也就是说，满足 $A_i=x$ 的 $i$ 中需要有至少一个 $B_i=A_i$。

考虑 $A_i\to B_i$，感性理解一下，每次 $A_i+1\to A_i$，都会有一个 $A_j$ 的增长停滞，为了使 $A_j$ 合法，需要有 $A_j=B_j$。于是可以认为，对所有整数 $x\in[A_i,B_i-1]$，需要存在一个 $B_j=x$。为了方便可以将 $B_i-1$ 拓展到 $B_i$。

总结一下，对于所有 $x\in[A_i,B_i]$ 的 $x$ 构成的集合 $S=\bigcup[A_i,B_i]$，以及所有 $B_i$ 构成的集合 $T=\bigcup\{B_i\}$，序列合法当且仅当 $S\subseteq T$。又因为有 $T\subseteq S$，所以只需要有 $|S|=|T|$。现在问题变为了如何计算一个区间内的 $|S|,|T|$。

从小到大扫描 $R$，此时 $|T|$ 比较好维护，考虑每个 $B_i$ 最后一次出现的下标是 $c_{B_i}$，只需要知道有多少 $c_{B_i}\ge L$ 即可，通过使用树状数组维护 $b_x=\sum [c_i=x]$ 可以做到。

接下来考虑维护 $|S|$。套用 $|T|$ 的方法，每次加入一个数时，相当于区间推平了一段 $c$。这可以使用 ODT 直接维护。每次修改一个 $c$ 的颜色段，相当于 $b$ 单点加减。

离散化时注意处理相离的 $[A_i, B_i]$。

总复杂度 $\Omicron(n\log n+q\log n)$。

:::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int maxn = 1500007;
struct BIT {
	int val[maxn], N;
	void init(int n) {
		N = n;
		fill(val + 1, val + 1 + N, 0);
	}
	void add(int x, int k) {
		for (; x <= N; x += x & (-x)) {
			val[x] += k;
		}
	}
	int ask(int x) {
		int e = 0;
		for (; x; x -= x & (-x)) {
			e += val[x];
		}
		return e;
	}
}tr1, tr2;
struct Qry {
	int l, id;
};
extern vector<int> array_operation(vector<int> A, vector<int> B, vector<int> L, vector<int> R) {
	int n = A.size(), q = L.size(), dnt = 0;
	vector<int> C(n * 4);
	for (int i = 0; i < n; i++) {
		C[dnt++] = A[i], C[dnt++] = B[i];
		C[dnt++] = A[i] + 1, C[dnt++] = B[i] + 1;
	}
	sort(C.begin(), C.end());
	C.erase(unique(C.begin(), C.end()), C.end());
	dnt = C.size();
	for (int i = 0; i < n; i++) {
		A[i] = lower_bound(C.begin(), C.end(), A[i]) - C.begin();
		B[i] = lower_bound(C.begin(), C.end(), B[i]) - C.begin();
	}
	tr1.init(n), tr2.init(n);
	set<int> st;
	vector<int> cr(dnt + 5), col(dnt + 5), buc(dnt + 5), ans(q);
	st.insert(0), cr[0] = dnt - 1;
	vector<Qry> vec[n];
	for (int i = 0; i < q; i++) vec[R[i]].emplace_back(Qry{L[i], i});
	for (int i = 0, p; i < n; i++) {
		if (buc[B[i]]) tr2.add(buc[B[i]], -1);
		buc[B[i]] = i + 1, tr2.add(i + 1, 1);
		
		auto itr = prev(st.upper_bound(B[i] + 1));
		if (*itr != B[i] + 1) {
			p = *itr;
			cr[B[i] + 1] = cr[p], cr[p] = B[i];
			col[B[i] + 1] = col[p];
			st.erase(itr), st.insert(p);
			if (B[i] < dnt) st.insert(B[i] + 1);
			itr = st.find(B[i] + 1);
		}
		auto itl = prev(st.upper_bound(A[i]));
		if (*itl != A[i]) {
			p = *itl;
			cr[A[i]] = cr[p], cr[p] = A[i] - 1;
			col[A[i]] = col[p];
			st.erase(itl), st.insert(p);
			st.insert(A[i]);
			itl = st.find(A[i]);
		}
		auto it = itl;
		for (int x, v; it != itr; it++) {
			x = *it, v = cr[x] - x + 1;
			if (col[x]) tr1.add(col[x], -v);
		}
		st.erase(itl, itr);
		st.insert(A[i]), cr[A[i]] = B[i], col[A[i]] = i + 1;
		tr1.add(i + 1, B[i] - A[i] + 1);

		for (auto x : vec[i]) {
			ans[x.id] = (tr1.ask(i + 1) - tr1.ask(x.l) == tr2.ask(i + 1) - tr2.ask(x.l));
		}
	}
	return ans;
}
```
:::
