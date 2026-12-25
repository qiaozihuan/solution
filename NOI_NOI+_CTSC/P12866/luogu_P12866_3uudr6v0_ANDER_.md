### Hint1

给出一个式子，刻画正确的选择方案。

### Hint2

给出正确方案的充要条件，并使用主席树上二分维护。

### Solution

二分答案，假设能操作 $K$ 轮，设 $x_i$ 表示第 $i$ 个袋子取了 $x_i$ 个红球。必须满足：

- $\max(0, K - Y_i)\le x_i \le \min(K, X_i)$。
- $\min\{X_i + Y_i\} \le K$。


且 $\sum x_i = \frac{nK}{2}$。

我们记 $L_i = \max(0, K - Y_i), R_i = \min(K, X_i)$。断言：

- 一组 $x_i$ 合法当且仅当 $\sum L_i \le \sum x_i \le \sum R_i$。

容易发现只要 $x$ 合法，就满足上述条件。现在尝试证明只要满足上述条件就一定能构造出合法 $x_i$，你发现限制很松，随便构造都能满足。可以先把 $L_i \le x_i$ 的限制满足，多的 $x_i$ 直接加即可。

所以能操作 $K$ 轮，推式子转化为：
$$
\frac{nK}{2} \le \min\left(\sum_i \min(K, X_i),\sum_{i}\min(K,Y_i) \right)
$$
只需维护区间点数，区间和即可判断。上主席树做到 $\Theta(n\log^2n)$。

直接在主席树上二分，注意特判叶子结点处的答案。就能做到 $\Theta(n\log n)$ 了。

### Code

``` cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
//#define MSOD

using namespace std;
using ll = long long;

const int N = 2e5 + 5;

int n, m, Q;
int X[N], Y[N], rt[N], rt1[N], Z[N * 2], f[N][25];

struct SGT {
	int tt;
	struct info {
		int ct;
		ll sm;
		info() {}
		info(int ct_, ll sm_) : ct(ct_), sm(sm_) {}
		friend info operator + (info x, info y) {
			return info(x.ct + y.ct, x.sm + y.sm);
		}
	};
	struct node {
		int ls, rs;
		info val;
		node() {}
		node(int ls_, int rs_, info val_) : ls(ls_), rs(rs_), val(val_) {}
	} t[N * 30];
	#define mid ((pl + pr) >> 1)
	void bld(int &p, int pl, int pr) {
		p = ++ tt;
		if(pl == pr) return;
		bld(t[p].ls, pl, mid), bld(t[p].rs, mid + 1, pr);
		return;
	}
	void upd(int &p, int q, int pl, int pr, int pos) {
		p = ++ tt;
		t[p] = t[q];
		if(pl == pr) {
			t[p].val.ct ++;
			t[p].val.sm += Z[pl];
			return;
		}
		if(pos <= mid) upd(t[p].ls, t[q].ls, pl, mid, pos);
		else upd(t[p].rs, t[q].rs, mid + 1, pr, pos);
		t[p].val.sm = t[t[p].ls].val.sm + t[t[p].rs].val.sm;
		t[p].val.ct = t[t[p].ls].val.ct + t[t[p].rs].val.ct;
		return;
	}
	int qry(int p, int q, int pl, int pr, ll sm_, ll sm1_, int k) {
		if(pl == pr) {
			int L = Z[pl], R = (pl == m ? 2e9 : Z[pl + 1] - 1);
			int c = L;
			sm_ += t[q].val.sm - t[p].val.sm;
			while(L <= R) {
				int md = (L + R) >> 1;
				if(sm_ + sm1_ * md >= (k * md + 1) / 2) c = md, L = md + 1;
				else R = md - 1;
			} 
			return c;
		}
		int x = mid + 1;
		ll tmp = sm_ + t[t[q].ls].val.sm - t[t[p].ls].val.sm;
		tmp += (ll)(t[t[q].rs].val.ct - t[t[p].rs].val.ct + sm1_) * Z[x];
		if(tmp >= (k * Z[x] + 1) / 2) return qry(t[p].rs, t[q].rs, mid + 1, pr, sm_ + t[t[q].ls].val.sm - t[t[p].ls].val.sm, sm1_, k);
		else return qry(t[p].ls, t[q].ls, pl, mid, sm_, sm1_ + (ll)(t[t[q].rs].val.ct - t[t[p].rs].val.ct), k);
	}
} T, T1;

int get(int l, int r) {
	int k = __lg(r - l + 1);
	return min(f[l][k], f[r - (1 << k) + 1][k]);
}

void init(signed n, signed Q, vector<signed> x_, vector<signed> y_) {
	memset(f, 0x3f, sizeof f);
	for(int i = 1 ; i <= n ; i ++) X[i] = x_[i - 1], f[i][0] = X[i], Z[++ m] = X[i];
	for(int i = 1 ; i <= n ; i ++) Y[i] = y_[i - 1], f[i][0] += Y[i], Z[++ m] = Y[i];
	for(int j = 1 ; (1 << j) <= n ; j ++) for(int i = 1 ; i + (1 << j) - 1 <= n ; i ++) f[i][j] = min(f[i][j - 1], f[i + (1 << j - 1)][j - 1]);
	sort(Z + 1, Z + m + 1);
	m = unique(Z + 1, Z + m + 1) - Z - 1;
	for(int i = 1 ; i <= n ; i ++) X[i] = lower_bound(Z + 1, Z + m + 1, X[i]) - Z, Y[i] = lower_bound(Z + 1, Z + m + 1, Y[i]) - Z;
	T.bld(rt[0], 1, m), T1.bld(rt1[0], 1, m);
	for(int i = 1 ; i <= n ; i ++) T.upd(rt[i], rt[i - 1], 1, m, X[i]), T1.upd(rt1[i], rt1[i - 1], 1, m, Y[i]);
	return;
}

signed max_prize(signed L, signed R) {
	L ++, R ++;
	int c = T.qry(rt[L - 1], rt[R], 1, m, 0, 0, R - L + 1);
	int c1 = T1.qry(rt1[L - 1], rt1[R], 1, m, 0, 0, R - L + 1);
	int mn = min({get(L, R), c, c1});
	return mn;
}
```
