# Description
给定序列 $a_{1\sim n}$ 和常数 $k$，$q$ 次查询 $(l,r)$，求：

$$\sum_{l\le i<j\le r}[(a_i\oplus a_j)\le k]$$

# Limitations
$1\le n,k,a_i\le 2\times 10^5$

$1\le q\le 10^6$

$1.5\text{s},128\text{MB}$

# Solution
另一道莫队二离板子。视 $n,V$ 同阶。

二次离线后需要维护一个集合 $S$，支持插入 $x$，查询 $\sum_{y\in S} [(x\oplus y)\le k]$，并且需要 $O(\sqrt n)-O(1)$。

直接用 Trie 做是单次 $O(\log n)$ 的，我们把 Trie 压缩一下，每层直接分出 $2^9$ 个儿子，变成两层。考虑插入，显然对 $0\le y\le k$，所有 $x\oplus y$ 可以拆成若干个区间，那么对每层开个大小 $2^9$ 的桶，修改时在桶上暴力加，查询直接查两层的桶即可，即可做到 $O(\sqrt n)-O(1)$。

复杂度 $O(n\sqrt n+n\sqrt q)$。

给个关键部分的代码。

::::info[code]
```cpp
struct Block {
	int k;
	vector<int> t1, t2;
	
	inline Block() {}
	inline Block(int _k) : k(_k) { clear(); }
	
	inline void clear() {
		t1.assign(V + 1, 0);
		t2.assign(V + 1, 0);
	}
	
	inline int bl(int v, int i) { return (v >> i) << i; }
	inline int br(int v, int i) { return bl(v, i) + (1 << i); }
	
	inline void add(int v) {
		for (int i = 17; i >= 9; i--) 
			if ((k + 1) >> i & 1) {
				const int l = bl(v, i) >> 9, r = br(v, i) >> 9;
				for (int j = l; j < r; j++) t2[j]++;
				v ^= 1 << i;
			}
		
		for (int i = 8; i >= 0; i--) 
			if ((k + 1) >> i & 1) {
				const int l = bl(v, i), r = br(v, i);
				for (int j = l; j < r; j++) t1[j]++;
				v ^= 1 << i;
			}
	}
	
	inline int query(int v) { return t1[v] + t2[v >> 9]; }
};
```
::::
