把询问离线，差分一下，问题变成了：

- 区间加，求区间历史平方和。

考虑矩乘。每个点维护一个长度为 $4$ 的向量，存当前和，当前平方和，历史平方和，区间长度。

复杂度 $\mathcal O(q \log n \times k^3)$，其中 $k=4$。

这题卡常吗？平时写矩乘养成循环展开的习惯就好了。

```cpp line-numbers
#include <bits/stdc++.h>

using namespace std;

const int N = 5e4 + 10, P = 1e9 + 7;

struct Vector {
	int a[4];
	Vector() {}
	Vector(int x, int y, int z, int w) { a[0] = x, a[1] = y, a[2] = z, a[3] = w; }
};

struct Matrix {
	int a[4][4];
	
	Matrix() {}
	Matrix(bool flg) { memset(a, 0, sizeof a); a[0][0] = a[1][1] = a[2][2] = a[3][3] = 1; }
	Matrix(int d) {
		memset(a, 0, sizeof a);
		a[0][0] = a[1][1] = a[2][2] = a[3][3] = a[1][2] = 1;
		a[0][1] = a[0][2] = 2ll * d % P;
		a[3][0] = d, a[3][1] = a[3][2] = 1ll * d * d % P;
	}
};

int n, m, q, l[N], r[N], x[N], res[N], a[N];

Matrix operator *(const Matrix A, const Matrix B) {
	Matrix res;
	res.a[0][0] = (1ll * A.a[0][0] * B.a[0][0] % P + 1ll * A.a[0][1] * B.a[1][0] % P + 1ll * A.a[0][2] * B.a[2][0] % P + 1ll * A.a[0][3] * B.a[3][0] % P) % P;
	res.a[0][1] = (1ll * A.a[0][0] * B.a[0][1] % P + 1ll * A.a[0][1] * B.a[1][1] % P + 1ll * A.a[0][2] * B.a[2][1] % P + 1ll * A.a[0][3] * B.a[3][1] % P) % P;
	res.a[0][2] = (1ll * A.a[0][0] * B.a[0][2] % P + 1ll * A.a[0][1] * B.a[1][2] % P + 1ll * A.a[0][2] * B.a[2][2] % P + 1ll * A.a[0][3] * B.a[3][2] % P) % P;
	res.a[0][3] = (1ll * A.a[0][0] * B.a[0][3] % P + 1ll * A.a[0][1] * B.a[1][3] % P + 1ll * A.a[0][2] * B.a[2][3] % P + 1ll * A.a[0][3] * B.a[3][3] % P) % P;
	res.a[1][0] = (1ll * A.a[1][0] * B.a[0][0] % P + 1ll * A.a[1][1] * B.a[1][0] % P + 1ll * A.a[1][2] * B.a[2][0] % P + 1ll * A.a[1][3] * B.a[3][0] % P) % P;
	res.a[1][1] = (1ll * A.a[1][0] * B.a[0][1] % P + 1ll * A.a[1][1] * B.a[1][1] % P + 1ll * A.a[1][2] * B.a[2][1] % P + 1ll * A.a[1][3] * B.a[3][1] % P) % P;
	res.a[1][2] = (1ll * A.a[1][0] * B.a[0][2] % P + 1ll * A.a[1][1] * B.a[1][2] % P + 1ll * A.a[1][2] * B.a[2][2] % P + 1ll * A.a[1][3] * B.a[3][2] % P) % P;
	res.a[1][3] = (1ll * A.a[1][0] * B.a[0][3] % P + 1ll * A.a[1][1] * B.a[1][3] % P + 1ll * A.a[1][2] * B.a[2][3] % P + 1ll * A.a[1][3] * B.a[3][3] % P) % P;
	res.a[2][0] = (1ll * A.a[2][0] * B.a[0][0] % P + 1ll * A.a[2][1] * B.a[1][0] % P + 1ll * A.a[2][2] * B.a[2][0] % P + 1ll * A.a[2][3] * B.a[3][0] % P) % P;
	res.a[2][1] = (1ll * A.a[2][0] * B.a[0][1] % P + 1ll * A.a[2][1] * B.a[1][1] % P + 1ll * A.a[2][2] * B.a[2][1] % P + 1ll * A.a[2][3] * B.a[3][1] % P) % P;
	res.a[2][2] = (1ll * A.a[2][0] * B.a[0][2] % P + 1ll * A.a[2][1] * B.a[1][2] % P + 1ll * A.a[2][2] * B.a[2][2] % P + 1ll * A.a[2][3] * B.a[3][2] % P) % P;
	res.a[2][3] = (1ll * A.a[2][0] * B.a[0][3] % P + 1ll * A.a[2][1] * B.a[1][3] % P + 1ll * A.a[2][2] * B.a[2][3] % P + 1ll * A.a[2][3] * B.a[3][3] % P) % P;
	res.a[3][0] = (1ll * A.a[3][0] * B.a[0][0] % P + 1ll * A.a[3][1] * B.a[1][0] % P + 1ll * A.a[3][2] * B.a[2][0] % P + 1ll * A.a[3][3] * B.a[3][0] % P) % P;
	res.a[3][1] = (1ll * A.a[3][0] * B.a[0][1] % P + 1ll * A.a[3][1] * B.a[1][1] % P + 1ll * A.a[3][2] * B.a[2][1] % P + 1ll * A.a[3][3] * B.a[3][1] % P) % P;
	res.a[3][2] = (1ll * A.a[3][0] * B.a[0][2] % P + 1ll * A.a[3][1] * B.a[1][2] % P + 1ll * A.a[3][2] * B.a[2][2] % P + 1ll * A.a[3][3] * B.a[3][2] % P) % P;
	res.a[3][3] = (1ll * A.a[3][0] * B.a[0][3] % P + 1ll * A.a[3][1] * B.a[1][3] % P + 1ll * A.a[3][2] * B.a[2][3] % P + 1ll * A.a[3][3] * B.a[3][3] % P) % P;
	return res;
}

Vector operator *(const Vector A, const Matrix B) {
	Vector res;
	res.a[0] = (1ll * A.a[0] * B.a[0][0] % P + 1ll * A.a[1] * B.a[1][0] % P + 1ll * A.a[2] * B.a[2][0] % P + 1ll * A.a[3] * B.a[3][0] % P) % P;
	res.a[1] = (1ll * A.a[0] * B.a[0][1] % P + 1ll * A.a[1] * B.a[1][1] % P + 1ll * A.a[2] * B.a[2][1] % P + 1ll * A.a[3] * B.a[3][1] % P) % P;
	res.a[2] = (1ll * A.a[0] * B.a[0][2] % P + 1ll * A.a[1] * B.a[1][2] % P + 1ll * A.a[2] * B.a[2][2] % P + 1ll * A.a[3] * B.a[3][2] % P) % P;
	res.a[3] = (1ll * A.a[0] * B.a[0][3] % P + 1ll * A.a[1] * B.a[1][3] % P + 1ll * A.a[2] * B.a[2][3] % P + 1ll * A.a[3] * B.a[3][3] % P) % P;
	return res;
}

struct Tree {
	struct Node {
		int l, r;
		Matrix tag;
		Vector v;
	}tr[N << 2];
	
	void pushup(int u) {
		tr[u].v.a[0] = (tr[u << 1].v.a[0] + tr[u << 1 | 1].v.a[0]) % P;
		tr[u].v.a[1] = (tr[u << 1].v.a[1] + tr[u << 1 | 1].v.a[1]) % P;
		tr[u].v.a[2] = (tr[u << 1].v.a[2] + tr[u << 1 | 1].v.a[2]) % P;
		tr[u].v.a[3] = (tr[u << 1].v.a[3] + tr[u << 1 | 1].v.a[3]) % P;
	}
	
	void build(int u = 1, int l = 1, int r = n) {
		tr[u].l = l, tr[u].r = r, tr[u].tag = Matrix(true);
		
		if (l == r) {
			tr[u].v = Vector(a[l], 1ll * a[l] * a[l] % P, 1ll * a[l] * a[l] % P, 1);
		} else {
			int mid = tr[u].l + tr[u].r >> 1;
			build(u << 1, l, mid), build(u << 1 | 1, mid + 1, r);
			pushup(u);
		}
	}
	
	void calc(int u, Matrix d) {
		tr[u].tag = tr[u].tag * d;
		tr[u].v = tr[u].v * d;
	}
	
	void pushdown(int u) {
		calc(u << 1, tr[u].tag), calc(u << 1 | 1, tr[u].tag);
		tr[u].tag = Matrix(true);
	}
	
	void modify(int u, int l, int r, int d) {
		if (tr[u].l >= l && tr[u].r <= r) calc(u, Matrix(d));
		else {
			int mid = tr[u].l + tr[u].r >> 1;
			pushdown(u);
			if (l <= mid) modify(u << 1, l, r, d);
			if (r > mid) modify(u << 1 | 1, l, r, d);
			pushup(u);
		}
	}
	
	int query(int u, int l, int r) {
		if (tr[u].l >= l && tr[u].r <= r) return tr[u].v.a[2];
		pushdown(u);
		int mid = tr[u].l + tr[u].r >> 1, res = 0;
		if (l <= mid) res = query(u << 1, l, r);
		if (r > mid) res = (res + query(u << 1 | 1, l, r)) % P;
		return res;
	}
}T;

vector<tuple<int, int, int>> que[N];

signed main() {
	cin >> n >> m >> q;
	for (int i = 1; i <= n; ++ i ) {
		cin >> a[i];
		a[i] = (a[i] + P) % P;
	}
	
	T.build();
	for (int i = 1; i <= m; ++ i ) {
		cin >> l[i] >> r[i] >> x[i];
		x[i] = (x[i] + P) % P;
	}
	
	for (int i = 1; i <= q; ++ i ) {
		int l, r, x, y;
		cin >> l >> r >> x >> y;
		que[y].emplace_back(l, r, i);
		if (x) que[x - 1].emplace_back(l, r, -i);
	}
	
	for (int i = 0; i <= m; ++ i ) {
		if (i) {
			T.modify(1, l[i], r[i], x[i]);
			if (l[i] > 1) T.modify(1, 1, l[i] - 1, 0);
			if (r[i] < n) T.modify(1, r[i] + 1, n, 0);
		}
		for (auto p : que[i]) {
			int l = get<0>(p), r = get<1>(p), id = get<2>(p);
			if (id > 0) res[id] = (res[id] + T.query(1, l, r)) % P;
			else res[-id] = (res[-id] - T.query(1, l, r) + P) % P;
		}
	}
	
	for (int i = 1; i <= q; ++ i ) cout << res[i] << '\n';
	
	return 0;
}
```

附一个代码生成器：

```cpp line-numbers
#include <bits/stdc++.h>

using namespace std;

signed main() {
	for (int i = 0; i < 4; ++ i ) {
		for (int j = 0; j < 4; ++ j ) {
			printf("res.a[%d][%d] = (", i, j);
			for (int k = 0; k < 4; ++ k ) {
				if (k) cout << "+ ";
				printf("1ll * A.a[%d][%d] * B.a[%d][%d] % P", i, k, k, j);
				if (k < 3) cout << ' ';
			}
			cout << ") % P;\n"; 
		}
	}
}
```
