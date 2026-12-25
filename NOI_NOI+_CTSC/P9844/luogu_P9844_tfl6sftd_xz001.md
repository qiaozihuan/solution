首先我们将询问离线，拆贡献，变成执行了 $y$ 次修改后的答案减去执行了 $x-1$ 次修改的答案。

然后变成了要区间加，维护区间历史和。

这是个非常奇怪的东西，我们考虑用矩阵维护。

每个位置维护一个向量 $[S,s^2,s,len]$，分别表示历史和，区间平方和，区间和，区间长度。

然后区间修改相当于区间乘一个矩阵，设区间加 $x$，则矩阵为：

$$
\begin{bmatrix}
 1 & 0 & 0 & 0\\
 1 & 1 & 0 & 0\\
 2x & 2x & 1 & 0\\
 x^2 & x^2 & x &1
\end{bmatrix}
$$

矩阵满足结合律和分配律，线段树即可。

记得对于非修改的区间也要维护历史和，直接相当于其他区间加 $0$ 即可。

然后发现会被卡常，因为这样常数很大，首先去除 ```long long```，然后下传标记的时候只在不是单位矩阵的时候下传，然后就可以小于 $2s$ 通过了。

代码：

```cpp
#include <bits/stdc++.h>

#define ls(x) ((x) << 1)
#define rs(x) ((x) << 1 | 1)

using namespace std;

const int N = 5e4 + 5, mod = 1e9 + 7;

int n, m, q, a[N], L[N], R[N], X[N], ans[N];

struct mat {
	int a[4][4];
	mat () {
		memset(a, 0, sizeof(a));
	}
	mat operator + (const mat b) const {
		mat c;
		for (int i = 0; i < 4; ++ i )
		    for (int j = 0; j < 4; ++ j )
		        c.a[i][j] = (a[i][j] + b.a[i][j]) % mod;
		        
		return c;
	}
	mat operator * (const mat b) const {
		mat c;
		for (int i = 0; i < 4; ++ i )
		    for (int j = 0; j < 4; ++ j )
		        for (int k = 0; k < 4; ++ k )
		            (c.a[i][j] += 1ll * a[i][k] * b.a[k][j] % mod) %= mod;
		            
		return c;
	}
	bool operator != (const mat b) const {
		for (int i = 0; i < 4; ++ i )
		    for (int j = 0; j < 4; ++ j )
		        if (a[i][j] != b.a[i][j])
		            return true;
		
		return false;
	}
	void output () {
		for (int i = 0; i < 4; ++ i ) {
			for (int j = 0; j < 4; ++ j ) cout << a[i][j] << ' ';
			cout << endl;
		}
	}
};

mat MUL (mat &a, mat &b) {
	mat c;
	for (int j = 0; j < 4; ++ j )
	    for (int k = 0; k < 4; ++ k )
	        (c.a[0][j] += 1ll * a.a[0][k] * b.a[k][j] % mod) %= mod;
	         
	return c;
} 

mat BASE;

struct node {
	int l, r;
	mat sum, mul;
};

node t[4 * N];

void push_up (int p) {
	t[p].sum = t[ls(p)].sum + t[rs(p)].sum;
	return;
}

void build (int l, int r, int p) {
	t[p].l = l, t[p].r = r;
	t[p].mul = BASE;
	if (l == r) {
		t[p].sum.a[0][0] = t[p].sum.a[0][1] = 1ll * a[l] * a[l] % mod;
	    t[p].sum.a[0][2] = (a[l] + mod) % mod;
	    t[p].sum.a[0][3] = 1;
	    return;
	}
	int mid = (l + r) >> 1;
	build (l, mid, ls(p));
	build (mid + 1, r, rs(p));
	push_up(p);
	return;
}

void lazy_tag (int p, mat d) {
	t[p].sum = MUL(t[p].sum, d);
	t[p].mul = t[p].mul * d;
	return;
}

void push_down (int p) {
	if (t[p].mul != BASE) {
		lazy_tag (ls(p), t[p].mul);
		lazy_tag (rs(p), t[p].mul);
    	t[p].mul = BASE;
	}
	return;
}

void update (int l, int r, int p, mat d) {
	if (l <= t[p].l && t[p].r <= r) {
		lazy_tag (p, d);
		return;
	}
	push_down(p);
	int mid = (t[p].l + t[p].r) >> 1;
	if (l <= mid) update (l, r, ls(p), d);
	if (r >  mid) update (l, r, rs(p), d);
	push_up(p);
	return;
}

int query (int l, int r, int p) {
	if (l <= t[p].l && t[p].r <= r) return t[p].sum.a[0][0];
	push_down(p);
	int mid = (t[p].l + t[p].r) >> 1;
	if (l <= mid && r > mid) return (query (l, r, ls(p)) + query (l, r, rs(p))) % mod;
	if (l <= mid) return query (l, r, ls(p));
	return query (l, r, rs(p));
}

struct que {
	int l, r, id, o;
};

vector <que> g[N];

signed main() {
//	freopen("pst.in","r",stdin);
//	freopen("pst.out","w",stdout);
	scanf("%d%d%d", &n, &m, &q);
	for (int i = 1; i <= n; ++ i ) scanf("%d", a + i);
	for (int i = 1; i <= m; ++ i ) scanf("%d%d%d", L + i, R + i, X + i);
	BASE.a[0][0] = BASE.a[1][1] = BASE.a[2][2] = BASE.a[3][3] = 1;
    for (int i = 1, l, r, x, y; i <= q; ++ i ) {
    	scanf("%d%d%d%d", &l, &r, &x, &y);
    	g[y].push_back({l, r, i, 1});
    	if (x) g[x - 1].push_back({l, r, i, -1});
	}
	build (1, n, 1);
	for (int i = 0; i <= m; ++ i ) {
		if (i) {
			mat d;
			d.a[0][0] = d.a[1][0] = d.a[1][1] = d.a[2][2] = d.a[3][3] = 1;
			d.a[2][0] = d.a[2][1] = (X[i] + mod) % mod * 2ll % mod;
			d.a[3][0] = d.a[3][1] = 1ll * X[i] * X[i] % mod;
			d.a[3][2] = (X[i] + mod) % mod;
//			cout << "K" << endl;
//			d.output();
//			cout << "I" << endl;
			update (L[i], R[i], 1, d);
			memset(d.a, 0, sizeof(d.a));
			d.a[0][0] = d.a[1][0] = d.a[1][1] = d.a[2][2] = d.a[3][3] = 1;
			if (L[i] > 1) update (1, L[i] - 1, 1, d);
			if (R[i] < n) update (R[i] + 1, n, 1, d); 
		}
		for (que j : g[i]) ans[j.id] = (ans[j.id] + 1ll * j.o * query (j.l, j.r, 1) + mod) % mod;
	}
	for (int i = 1; i <= q; ++ i ) printf("%d\n", ans[i]);
	return 0;
}
```
