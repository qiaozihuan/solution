# Description
给定序列 $a_{0\sim n-1},b_{0\sim n-1},c_{0\sim m-1},d_{0\sim m-1}$，其中 $a,c$ 递增，$b,d$ 递减。

定义 $w(i,j)=(a_i+c_j)\times (b_i+d_j)$。

$q$ 次查询 $(l_k,r_k,L_k,R_k)$，求：

$$\max_{l_k\le i\le r_k}\max_{L_k\le j\le R_k} w(i,j)$$

# Limitations
$1\le n,m,q\le 10^5$

$1\le a_i,b_i,c_j,d_j\le 10^9$

$0\le l_k\le r_k\le n-1$

$0\le L_k\le R_k\le m-1$

$6\text{s},1000\text{MB}$

# Solution
视 $n,m,q$ 同阶。显然 $w$ 具有决策单调性，由于需要查询考虑使用二分连续段的方法。

维护若干个 $(l,r,x)$ 表示 $[l,r]$ 的最优决策是 $x$。从右往左，加入一个 $x^\prime$ 后，只需把一段后缀的决策改为 $x^\prime$。我们先把所有 $x$ 更劣的整段都弹掉，然后在剩下的最后一段二分出满足 $x$ 更优的最后一个 $p$（若没有段则 $p=-1$），那么从 $p+1$ 开始都是 $x^\prime$ 更优。从左到右加入同理。

把第二维 $j$ 分块。对于散块，对第一维 $i$ 猫树分治，对每层从 $\text{mid}$ 分别向两边扫描线，把扫到的 $i$ 加入，然后处理和 $i$ 有关的询问，由于第二维只有 $O(\sqrt n)$ 个点，可以对每个询问二分出 $L$ 所属的段，移动指针求出每个 $j\in [L,R]$ 的决策，复杂度 $O(n\log^2 n+n\sqrt n)$。

对于整块逐块处理，把当前块的 $j$ 都加入，求出 $f_i$ 表示 $j$ 在块内，固定 $i$ 的最优 $w(i,j)$，然后对 $f_i$ 做 RMQ 即可，使用 $O(n)-O(1)$ RMQ 可以做到 $O(n\sqrt n)$。

时间复杂度 $O(n\sqrt n+n\log^2n)$，空间复杂度 $O(n)$，实测把 std 碾了。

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

// By jiangly
template<class T,
    class Cmp = less<T>>
struct RMQ {
    const Cmp cmp = Cmp();
    static constexpr unsigned B = 64;
    int n;
    vector<vector<T>> a;
    vector<T> pre, suf, ini;
    vector<ui64> stk;
    RMQ() {}
    RMQ(const vector<T> &v) {
        init(v);
    }
    void init(const vector<T> &v) {
        n = v.size();
        pre = suf = ini = v;
        stk.resize(n);
        if (!n) {
            return;
        }
        const int M = (n - 1) / B + 1;
        const int lg = __lg(M);
        a.assign(lg + 1, vector<T>(M));
        for (int i = 0; i < M; i++) {
            a[0][i] = v[i * B];
            for (int j = 1; j < B && i * B + j < n; j++) {
                a[0][i] = min(a[0][i], v[i * B + j], cmp);
            }
        }
        for (int i = 1; i < n; i++) {
            if (i % B) {
                pre[i] = min(pre[i], pre[i - 1], cmp);
            }
        }
        for (int i = n - 2; i >= 0; i--) {
            if (i % B != B - 1) {
                suf[i] = min(suf[i], suf[i + 1], cmp);
            }
        }
        for (int j = 0; j < lg; j++) {
            for (int i = 0; i + (2 << j) <= M; i++) {
                a[j + 1][i] = min(a[j][i], a[j][i + (1 << j)], cmp);
            }
        }
        for (int i = 0; i < M; i++) {
            const int l = i * B;
            const int r = min(1U * n, l + B);
            ui64 s = 0;
            for (int j = l; j < r; j++) {
                while (s && cmp(v[j], v[__lg(s) + l])) {
                    s ^= 1ULL << __lg(s);
                }
                s |= 1ULL << (j - l);
                stk[j] = s;
            }
        }
    } 
    T operator()(int l, int r) {
        if (l / B != r / B) {
            T ans = min(suf[l], pre[r], cmp);
            l = l / B + 1;
            r = r / B - 1;
            if (l <= r) {
                int k = __lg(r - l + 1);
                ans = min({ans, a[k][l], a[k][r - (1 << k) + 1]}, cmp);
            }
            return ans;
        } else {
            int x = B * (l / B);
            return ini[__builtin_ctzll(stk[r] >> (l - x)) + l];
        }
    }
};

struct Seg {
	int l, r, x; Seg() {}
	Seg(int l, int r, int x)
		: l(l), r(r), x(x) {}
};

struct Query {
	int l, r, L, R, id; Query() {}
	Query(int l, int r, int L, int R, int id)
		: l(l), r(r), L(L), R(R), id(id) {}
};

vector<i64> build_teams(vector<int> a, vector<int> b, vector<int> c, vector<int> d,
						vector<int> ql, vector<int> qr, vector<int> QL, vector<int> QR) {
	const int n = a.size(), m = c.size(), q = ql.size();
	auto w = [&](int i, int j) {
		return 1LL * (a[i] + c[j]) * (b[i] + d[j]);
	};
	
	vector<Seg> seg;
	auto push = [&](int i) {
		while (!seg.empty() && w(seg.back().l, seg.back().x) <= w(seg.back().l, i)) seg.pop_back();
		if (seg.empty()) seg.emplace_back(0, n - 1, i);
		else {
			int L = seg.back().l, R = seg.back().r, p = L;
			while (L <= R) {
				const int mid = (L + R) >> 1;
				if (w(mid, seg.back().x) > w(mid, i)) p = mid, L = mid + 1;
				else R = mid - 1;
			}
			seg.back().r = p;
			if (p + 1 < n) seg.emplace_back(p + 1, n - 1, i);
		}
	};
	
	auto pushl = [&](int i) {
		while (!seg.empty() && w(seg.back().x, seg.back().l) <= w(i, seg.back().l)) seg.pop_back();
		if (seg.empty()) seg.emplace_back(0, m - 1, i);
		else {
			int L = seg.back().l, R = seg.back().r, p = L;
			while (L <= R) {
				const int mid = (L + R) >> 1;
				if (w(seg.back().x, mid) > w(i, mid)) p = mid, L = mid + 1;
				else R = mid - 1;
			}
			seg.back().r = p;
			if (p + 1 < m) seg.emplace_back(p + 1, m - 1, i);
		}
	};
	
	auto pushr = [&](int i) {
		while (!seg.empty() && w(seg.back().x, seg.back().r) <= w(i, seg.back().r)) seg.pop_back();
		if (seg.empty()) seg.emplace_back(0, m - 1, i);
		else {
			int L = seg.back().l, R = seg.back().r, p = R;
			while (L <= R) {
				const int mid = (L + R) >> 1;
				if (w(seg.back().x, mid) > w(i, mid)) p = mid, R = mid - 1;
				else L = mid + 1;
			}
			seg.back().l = p;
			if (p - 1 >= 0) seg.emplace_back(0, p - 1, i);
		}
	};
	
	auto ask = [&](int l, int r, int x) {
		i64 ans = 0;
		for (int j = l; j <= r; j++) chmax(ans, w(x, j));
		return ans;
	};
	
	auto askl = [&](int l, int r) {
		int L = 0, R = (int)seg.size() - 1, p = 0;
		while (L <= R) {
			const int mid = (L + R) >> 1;
			if (seg[mid].l <= l) p = mid, L = mid + 1;
			else R = mid - 1;
		}
		
		i64 ans = 0;
		for (int j = l; j <= r; j++) {
			while (p < (int)seg.size() && seg[p].r < j) p++;
			chmax(ans, w(seg[p].x, j));
		}
		return ans;
	};
	
	auto askr = [&](int l, int r) {
		int L = 0, R = (int)seg.size() - 1, p = (int)seg.size() - 1;
		while (L <= R) {
			const int mid = (L + R) >> 1;
			if (r <= seg[mid].r) p = mid, L = mid + 1;
			else R = mid - 1;
		}
		
		i64 ans = 0;
		for (int j = r; j >= l; j--) {
			while (p < (int)seg.size() && j < seg[p].l) p++;
			chmax(ans, w(seg[p].x, j));
		}
		return ans;
	};
	
	vector<i64> ans(q);
	vector<vector<Query>> adj(n);
	auto conquer = [&](auto &&self, int l, int r, const vector<Query>& qry) {
		if (l == r) {
			for (auto q : qry) chmax(ans[q.id], ask(q.L, q.R, l));
			return;
		}
		
		const int mid = (l + r) >> 1;
		vector<Query> lft, rht;
		for (auto q : qry) {
			if (q.r <= mid) lft.push_back(q);
			else if (q.l > mid) rht.push_back(q);
			else adj[q.l].push_back(q), adj[q.r].push_back(q);
		}
		
		seg.clear();
		for (int i = mid; i >= l; i--) {
			pushl(i);
			for (auto q : adj[i]) chmax(ans[q.id], askl(q.L, q.R));
			adj[i].clear();
		}
		
		seg.clear();
		for (int i = mid + 1; i <= r; i++) {
			pushr(i);
			for (auto q : adj[i]) chmax(ans[q.id], askr(q.L, q.R));
			adj[i].clear();
		}
		
		self(self, l, mid, lft);
		self(self, mid + 1, r, rht);
	};
	
	vector<i64> f(n);
	vector<Query> qry;
	RMQ<i64, greater<i64>> rmq;
	auto solve = [&](int l, int r) {
		seg.clear();
		for (int i = r; i >= l; i--) push(i);
		for (int i = 0; i < (int)seg.size(); i++) {
			for (int j = seg[i].l; j <= seg[i].r; j++)
				f[j] = w(j, seg[i].x);
		}
		rmq.init(f);
		
		for (int i = 0; i < q; i++) {
			int L = max(QL[i], l), R = min(QR[i], r);
			if (L > R) continue;
			if (L == l && R == r) chmax(ans[i], rmq(ql[i], qr[i]));
			else qry.emplace_back(ql[i], qr[i], L, R, i);
		}
	};
	
	const int B = 512, blocks = (m - 1) / B + 1;
	for (int i = 0; i < blocks; i++) {
		int L = i * B, R = min(L + B, m) - 1;
		solve(L, R);
	}
	conquer(conquer, 0, n - 1, qry);
	return ans;
}


int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, m; cin >> n >> m;
	vector<int> a(n), b(n), c(m), d(m);
	for (int i = 0; i < n; i++) cin >> a[i] >> b[i];
	for (int i = 0; i < m; i++) cin >> c[i] >> d[i];
	
	int q; cin >> q;
	vector<int> ql(q), qr(q), QL(q), QR(q);
	for (int i = 0; i < q; i++) {
		cin >> ql[i] >> qr[i] >> QL[i] >> QR[i];
	}
	
	auto ans = build_teams(a, b, c, d, ql, qr, QL, QR);
	for (int i = 0; i < q; i++) cout << ans[i] << '\n';
	return 0;
}
```
::::
