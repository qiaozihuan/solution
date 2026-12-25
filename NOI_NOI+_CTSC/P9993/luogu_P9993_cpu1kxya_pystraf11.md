# Description
给定序列 $a=(a_1,a_2,\cdots,a_n)$ 和 $h$（初始为 $a$），有 $m$ 个操作分两种：

 - `1 l r x`：对每个 $l\le i\le r$ 执行 $a_i \gets a_i+x$。
 - `2 l r x`：求 $\max\limits_{l\le i\le r,a_i < x} h_i$，若没有满足的 $i$ 输出 $-\infty$。

每次操作后，对每个 $i \in [1,n]$ 执行 $h_i \gets \max(a_i,h_i)$。

# Limitations
$1 \le n,m \le 5\times 10^5$

$|a_i|,|x| \le 10^9$

$\textcolor{red}{40\text{s}},512\text{MB}$

# Solution
发现线段树不好维护，考虑分块，每块维护 $a_i$ 和 $h_i$。

对于每个块，维护块内 $a_i$ 排序后结果 $p_i$，按 $a_i$ 升序排序顺序的前缀历史最值 $\textit{hpre}_i$，加标记 $\textit{add}$，历史最值加标记 $\textit{hadd}$，标记维护仿照 [P4314](https://www.luogu.com.cn/problem/P4314) 写就行。

修改时，整块打标记，散块的 $a_i$ 和 $h_i$ 直接暴力改，$p_i$ 按是否被影响分成两部分，然后归并。 

查询时散块暴力，整块在 $p_i$ 上二分，然后直接查 $\textit{hpre}$，记得考虑标记。

时间复杂度 $O((n+m)\sqrt{n}\log{n})$，空间复杂度 $O(n)$，时限很大所以能过。

# Code
$4.54\text{KB},2.54\text{min},25.36\text{MB}\;\texttt{(in total, C++ with O2)}$
```cpp
// Problem: P9993 [Ynoi Easy Round 2024] TEST_133
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P9993
// Memory Limit: 512 MB
// Time Limit: 40000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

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

constexpr i64 inf = 3e18;

struct Pair {
	i64 val;
	int id;
	inline Pair() {}
	inline Pair(i64 _val, int _id) : val(_val), id(_id) {}
	inline bool operator<(const Pair& rhs) const { 
	    return (val == rhs.val) ? (id < rhs.id) : (val < rhs.val);
	}
};

struct Block {
    int n, B, blocks;
    vector<int> bel, L, R;
    vector<i64> a, hist, pre, tag, htag;
    vector<Pair> sorted;
    
    inline Block() {}
    inline Block(const vector<i64>& a) {
        this->a = this->hist = a;
        n = a.size();
        B = sqrt(n);
        blocks = (n + B - 1) / B;
        
        bel.resize(n);
        L.resize(blocks);
        R.resize(blocks);
        pre.resize(n);
        tag.resize(blocks);
        htag.resize(blocks);
        sorted.resize(n);
        
        for (int i = 0; i < blocks; i++) {
            L[i] = i * B;
            R[i] = min(L[i] + B - 1, n - 1);
            for (int j = L[i]; j <= R[i]; j++) {
            	bel[j] = i;
            	sorted[j] = Pair(a[j], j);
            }
            build(i, true);
        }
    }
    
    inline void pushdown(int b) {
        for (int i = L[b]; i <= R[b]; i++) {
            chmax(hist[i], a[i] + htag[b]);
            a[i] += tag[b];
            sorted[i].val += tag[b];
        }
        tag[b] = htag[b] = 0;
    }
    
    inline void build(int b, bool full) {
    	if (full) std::stable_sort(sorted.begin() + L[b], sorted.begin() + R[b] + 1);
    	pre[L[b]] = hist[sorted[L[b]].id];
        for (int i = L[b] + 1; i <= R[b]; i++) {
            pre[i] = max(pre[i - 1], hist[sorted[i].id]);
        }
    }
    
    inline void resort(int b, int l, int r, int k) {
    	vector<Pair> lef, rig;
    	for (int i = L[b]; i <= R[b]; i++) {
    		if (l <= sorted[i].id && sorted[i].id <= r) {
    			lef.emplace_back(sorted[i].val + k, sorted[i].id);
    		} 
    		else rig.push_back(sorted[i]);
    	}
    	
    	merge(
    	    lef.begin(), lef.end(),
    	    rig.begin(), rig.end(),
    	    sorted.begin() + L[b]
    	);
    }
    
    inline i64 find(int b, int k) {
    	auto it = lower_bound(
    	    sorted.begin() + L[b], 
    	    sorted.begin() + R[b] + 1, 
    	    Pair(k - tag[b], 0)
    	) - 1;
    	
        if (sorted.begin() + L[b] <= it) {
            return std::max(pre[it - sorted.begin()], it->val + htag[b]);
        }
        return -inf;
    } 
    
    inline void _add(int l, int r, int k) {
    	const int bl = bel[l];
        pushdown(bl);
        for (int i = l; i <= r; i++) {
            a[i] += k;
            chmax(hist[i], a[i]);
        }
        resort(bl, l, r, k);
        build(bl, false);
    }
    
    inline void add(int l, int r, int k) {
    	const int bl = bel[l], br = bel[r];
        if (bl == br) return _add(l, r, k);
        _add(l, R[bl], k);
        for (int i = bl + 1; i < br; i++) {
            tag[i] += k;
            chmax(htag[i], tag[i]);
        }
        _add(L[br], r, k);
    }
    
    inline i64 _query(int l, int r, int k) {
        i64 ans = -inf;
        for (int i = l; i <= r; i++) {
            if (a[i] + tag[bel[i]] < k) {
                chmax(ans, hist[i]);
                chmax(ans, a[i] + htag[bel[i]]);
            }
        }
        return ans;
    }
    
    inline i64 query(int l, int r, int k) {
    	const int bl = bel[l], br = bel[r];
        if (bl == br) return _query(l, r, k);
        i64 ans = _query(l, R[bl], k);
        for (int i = bl + 1; i < br; i++) chmax(ans, find(i, k));
        chmax(ans, _query(L[br], r, k));
        return ans;
    }
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, m;
	scanf("%d %d", &n, &m);
	
	vector<i64> a(n);
	for (int i = 0; i < n; i++) scanf("%lld", &a[i]);
	
	Block blk(a);
	for (int i = 0, op, l, r, k; i < m; i++) {
	    scanf("%d %d %d %d", &op, &l, &r, &k);
	    l--, r--;
	    
	    if (op == 1) blk.add(l, r, k);
	    else {
	        i64 ans = blk.query(l, r, k);
	        if (ans == -inf) printf("-inf\n");
	        else printf("%lld\n", ans);
	    }
	}
	
	return 0;
}
```
