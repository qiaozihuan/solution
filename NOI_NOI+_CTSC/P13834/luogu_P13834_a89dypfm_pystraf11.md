# Description
给定序列 $p_1\sim p_k$，$m$ 个集合 $S_1\sim S_m$，其中元素值域 $[1,n]$，维护 $w_1\sim w_n$，初始为全 $0$。

$q$ 次操作分两种，要求**强制在线**：

- $1\;l\;r\;v$：对每个 $i\in[l,r],j\in S_{p_i}$，将 $w_j$ 加 $v$。
- $2\;L\;R$：查询 $(\sum_{i\in [L,R]}w_i)\bmod 2^{32}$。

# Limitations
$1\le n,k,m,q\le 10^5$

$1\le \sum |S_i|\le 3\times 10^5$

$1\le l\le r\le k,0\le v\le 2^{16}$

$1\le L\le R\le n$

$4\text{s},512\text{MB}$

# Solution
视 $n,k,m,q$ 同阶，把所有 $S_i$ 拍平成若干 $(x,\text{id})$ 的对，表示一个 $x\in S_\text{id}$，然后按 $x$ 排序记为序列 $A$，维护 $A_i$ 对查询的贡献 $W_i$。

对 $A$ 分块，设块长为 $S$，同时对 $p$ 分块，设块长为 $T$。把查询变为求 $\sum_{i\in [L,R]}W_i$，修改变成对于 $j\in [l,r]$，将 $\text{id}_i=p_j$ 的 $W_i$ 加。

考虑散块查询，对每个 $p$ 块预处理 $g_i$ 表示块内 $p_j=\text{id}_i$ 的数量，维护整块修改的 $\text{tag}$，所有 $p_j=i$ 位置的散块修改的贡献 $\text{ext}_i$。查询时整块修改贡献 $\text{tag}\times (\sum_{i\in [L,R]} f_i)$，散块修改贡献 $\sum_{i\in [L,R]} \text{ext}_{\text{id}_i}$。

考虑整块查询，对每个 $A$ 块预处理 $f_j$ 表示块内的 $\text{id}_i=p_j$ 的数量，维护块内和 $\text{sum}$。一次修改 $(l,r,v)$ 对 $\text{sum}$ 的贡献是 $v\times (\sum_{j\in [l,r]} f_j)$。

把上述部分拼起来即可，取 $S=O(\sqrt {|A|}),T=O(\sqrt n)$，复杂度 $O(|A|\sqrt n+n\sqrt {|A|})$。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using ui64 = unsigned long long;
using i128 = __int128;
using ui128 = unsigned __int128;
using f4 = float;
using f8 = double;
using f16 = long double;

template<class T>
bool chmax(T &a, const T &b){
	if(a < b){ a = b; return true; }
	return false;
}

template<class T>
bool chmin(T &a, const T &b){
	if(a > b){ a = b; return true; }
	return false;
}

constexpr int B = 1024;
using pii = pair<int, int>;

struct Block1 {
	int n, blocks;
	vector<int> L, R;
	vector<unsigned> sum;
	vector<vector<unsigned>> f;
	
	inline Block1() {}
	inline void init(const vector<pii>& a, const vector<int>& b, int m) {
		n = a.size(), blocks = (n + B - 1) / B;
		L.resize(blocks), R.resize(blocks);
		sum.resize(blocks);
		
		for (int i = 0; i < blocks; i++) {
			L[i] = i * B;
			R[i] = min((i + 1) * B, n) - 1;
		}
		
		int k = b.size();
		f.resize(blocks, vector<unsigned>(k + 1));
		vector<int> buc(m);
		
		for (int i = 0; i < blocks; i++) {
			for (int j = L[i]; j <= R[i]; j++) buc[a[j].second]++;
			for (int j = 0; j < k; j++) f[i][j + 1] = f[i][j] + buc[b[j]];
			for (int j = L[i]; j <= R[i]; j++) buc[a[j].second]--;
		}
	}
	
	void update(int l, int r, unsigned x) {
		for (int i = 0; i < blocks; i++) sum[i] += (f[i][r + 1] - f[i][l]) * x;
	}
	
	unsigned query(int l, int r) {
		unsigned res = 0;
		int bl = l / B, br = r / B;
		for (int i = bl + 1; i < br; i++) res += sum[i];
		return res;
	}
};

struct Block2 {
	int k, blocks;
	vector<pii> a;
	vector<int> L, R, b;
	vector<unsigned> tag, ext;
	vector<vector<unsigned>> f;
	
	inline Block2() {}
	inline void init(const vector<pii>& _a, const vector<int>& _b, int m) {
		a = _a, b = _b;
		k = b.size(), blocks = (k + B - 1) / B;
		L.resize(blocks), R.resize(blocks);
		tag.resize(blocks), ext.resize(m);
		
		for (int i = 0; i < blocks; i++) {
			L[i] = i * B;
			R[i] = min((i + 1) * B, k) - 1;
		}
		
		int n = a.size();
		f.resize(blocks, vector<unsigned>(n + 1));
		vector<int> buc(m);
		
		for (int i = 0; i < blocks; i++) {
			for (int j = L[i]; j <= R[i]; j++) buc[b[j]]++;
			for (int j = 0; j < n; j++) f[i][j + 1] = f[i][j] + buc[a[j].second];
			for (int j = L[i]; j <= R[i]; j++) buc[b[j]]--;
		}
	}
	
	void update(int l, int r, unsigned x) {
		int bl = l / B, br = r / B;
		if (bl == br) {
			for (int i = l; i <= r; i++) ext[b[i]] += x;
			return;
		}
		for (int i = l; i <= R[bl]; i++) ext[b[i]] += x;
		for (int i = L[br]; i <= r; i++) ext[b[i]] += x;
		for (int i = bl + 1; i < br; i++) tag[i] += x;
	}
	
	unsigned query(int l, int r) {
		unsigned res = 0;
		for (int i = 0; i < blocks; i++) res += tag[i] * (f[i][r + 1] - f[i][l]);
		for (int i = l; i <= r; i++) res += ext[a[i].second];
		return res;
	}
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, k, m, q;
	cin >> n >> k >> m >> q;
	
	vector<int> b(k);
	for (int i = 0; i < k; i++) cin >> b[i], b[i]--;
	
	vector<pii> a;
	for (int i = 0, len; i < m; i++) {
		cin >> len;
		for (int j = 0, x; j < len; j++) {
			cin >> x, x--;
			a.emplace_back(x, i);
		}
	}
	sort(a.begin(), a.end());
	
	Block1 ds1;
	Block2 ds2;
	ds1.init(a, b, m);
	ds2.init(a, b, m);
	
	auto update = [&](int l, int r, unsigned x) {
		ds1.update(l, r, x);
		ds2.update(l, r, x);
	};
	
	auto query = [&](int l, int r) {
		l = lower_bound(a.begin(), a.end(), pii(l, 0)) - a.begin();
		r = lower_bound(a.begin(), a.end(), pii(r, m)) - a.begin() - 1;
		int bl = l / B, br = r / B;
		if (bl == br) return ds2.query(l, r);
		else return ds1.query(l, r) + ds2.query(l, ds1.R[bl]) + ds2.query(ds1.L[br], r);
	};
	
	unsigned short last = 0;
	for (int i = 0, op, l, r; i < q; i++) {
		cin >> op >> l >> r;
		l ^= last, r ^= last, l--, r--;
		if (op == 1) {
			unsigned x; cin >> x;
			update(l, r, x);
		}
		else {
			unsigned ans = query(l, r);
			cout << ans << '\n';
			last = ans;
		}
	}
	
	return 0;
}
```
