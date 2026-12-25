# Description
给定序列 $a=(a_1,a_2,\cdots,a_n)$。

记将 $a_l\sim a_r$ 中的数进行前 $k$ 轮 **升序** 冒泡排序后得到的序列为 $f(l,r,k)$。

回答 $q$ 次查询 $(l,r,k,L,R)$，设 $b=f(l,r,k)$，求 $
\sum_{i=L}^R b_i$。

# Limitations
$2\le n\le 10^6$

$1\le q\le 5\times 10^5$

$1\le a_i\le 10^9$

$1\le l\le r\le n$

$1\le k\le r-l$

$1\le L\le R\le r-l+1$

$3\text{s},1024\text{MB}$

# Solution
注意到 $k$ 轮冒泡后前 $k$ 大的数会被移动至末尾。

由此可得 $f(l,r,k)$ 的前 $x$ 个数之和，等于 $a$ 的区间 $[l,\min(l+x+k-1,r)]$ 中前 $x$ 小的数之和。

求区间前 $x$ 小的数之和可以在主席树上二分，回答时用前缀相减即可，做完了。

对 $a$ 离散化，可以做到时间 $O((n+q)\log n)$，空间 $O(n\log n)$。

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

constexpr int V = 1e9;
namespace tree {
	struct node {
		int ls, rs;
		int cnt;
		i64 sum;
		
		inline node() { ls = rs = -1, cnt = sum = 0; }
	};
	
	#define ls(u) (~u ? pool[u].ls : -1)
	#define rs(u) (~u ? pool[u].rs : -1)
	#define cnt(u) (~u ? pool[u].cnt : 0)
	#define sum(u) (~u ? pool[u].sum : 0)
	
	constexpr int cap = 3.3e7 + 10;
	node pool[cap]; int ptr = 0;
	vector<int> ind;
	
	void update(int& u, int v, int l, int r, int p, int x) {
		u = ptr++;
		if (~v) pool[u] = pool[v]; pool[u].cnt++, pool[u].sum += x;
		if (l == r) return;
		const int mid = (l + r) >> 1;
		if (p <= mid) update(pool[u].ls, ls(v), l, mid, p, x);
		else update(pool[u].rs, rs(v), mid + 1, r, p, x);
	}
	
	i64 query(int u, int v, int l, int r, int &c) {
		if (l == r) {
            int t = min(c, cnt(u) - cnt(v));
            c -= t;
            return 1LL * t * ind[l];
        }
        
        if (cnt(u) - cnt(v) <= c) {
            c -= cnt(u) - cnt(v);
            return sum(u) - sum(v);
        }
        
        const int mid = (l + r) >> 1;
        i64 res = query(ls(u), ls(v), l, mid, c);
        if (c) res += query(rs(u), rs(v), mid + 1, r, c);
        return res;
	}
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, q;
	cin >> n >> q;
	
	vector<int> a(n);
	for (int i = 0; i < n; i++) cin >> a[i];
	
	auto disc = a;
	sort(disc.begin(), disc.end());
	disc.erase(unique(disc.begin(), disc.end()), disc.end());
	for (int i = 0; i < n; i++) a[i] = lower_bound(disc.begin(), disc.end(), a[i]) - disc.begin();
	tree::ind = disc;
	
	vector<int> root(n + 1, -1);
	for (int i = 0; i < n; i++) tree::update(root[i + 1], root[i], 0, disc.size() - 1, a[i], disc[a[i]]);
	
	auto F = [&](int l, int r, int k, int x) {
		return tree::query(root[min(l + x + k, r + 1)], root[l], 0, disc.size() - 1, x);
	};
	
	for (int i = 0, l, r, k, L, R; i < q; i++) {
		cin >> l >> r >> k >> L >> R;
		l--, r--;
		cout << F(l, r, k, R) - F(l, r, k, L - 1) << '\n';
	}
	
	return 0;
}
```
::::
