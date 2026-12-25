# Sol

[P16702 [MCO 2026] 雨水收集 - 洛谷](https://www.luogu.com.cn/problem/P16702)
数据结构题。

首先，令 $L_i = \max\limits_{l = 1}^i h_j, R_i = \max\limits_{j = i}^r h_j$ 容易得到。

$$ans = \sum\limits_{i = l}^r\min(L_i, R_i) - h_i$$

进行转化得到。

$$ans = \sum\limits_{i = l}^rL_i + R_i - \max(L_i, R_i) - h_i$$

$$ans = \sum\limits_{i = l}^rL_i + R_i - (\max\limits_{j = l}^r h_i) - h_i$$

后面两个容易维护，观察发现，前两个是有关前缀和后缀的。不好 `pushup`，所以每次 `pushup` 时做一个线段树上二分。即单侧递归线段树。

对于单侧递归线段树的区间查询，需要先把区间统计下来，直接对区间合并，而不再树上。

# Gain

- $\min(a, b) = a + b - \max(a, b)$ 当 $a, b$ 本身是最大值时有奇效。
- 单侧递归线段树，相当于套了一个线段树二分。

# Code

```cpp
#include<bits/stdc++.h>
#define int long long

using namespace std;
using ll = long long;

const int N = 5e6 + 5, INF = 1e18;

struct Node {
	ll mx, sum, a, b;
};

struct Seg {
	int u, l, r;
};

int n, q;
ll h[N], tg[N << 2];
Node t[N << 2], E = {-INF, 0, 0, 0};
vector<Seg> s;

void Mark(int u, ll l, ll r, ll v) {
	t[u].mx += v;
	t[u].sum += (r - l + 1) * v;
	t[u].a += (r - l + 1) * v;
	t[u].b += (r - l + 1) * v;
	tg[u] += v;
	return ;
} 

void Down(int u, int l, int r) {
	if (tg[u]) {
		int mid = l + r >> 1;
		Mark(u << 1, l, mid, tg[u]);
		Mark(u << 1 | 1, mid + 1, r, tg[u]);
		tg[u] = 0;
	}
	return ;
}

ll Calc1(int u, int l, int r, ll pre) {
	if (l == r) {
		return max(t[u].mx, pre);
	}
	Down(u, l, r);
	int mid = l + r >> 1;
	if (pre > t[u << 1].mx) {
		return (mid - l + 1) * pre + Calc1(u << 1 | 1, mid + 1, r, pre);
	} else {
		return Calc1(u << 1, l, mid, pre) + t[u].a - t[u << 1].a;
	}
}

ll Calc2(int u, int l, int r, ll pre) {
//	cout << u << ' ' << l << ' ' << r << ' ' << pre << ' ' << t[u].mx << ' ' << t[u << 1 | 1].mx << '\n'; 
	if (l == r) {
		return max(t[u].mx, pre);
	}
	Down(u, l, r);
	int mid = l + r >> 1;
	if (t[u << 1 | 1].mx < pre) {
		return Calc2(u << 1, l, mid, pre) + (r - mid) * pre;
	} else {
		return t[u].b - t[u << 1 | 1].b + Calc2(u << 1 | 1, mid + 1, r, pre);
	}
}

Node Up(int u, int l, int r, Node a, Node b) {
	Node c = E;
	int mid = l + r >> 1;
	c.mx = max(a.mx, b.mx);
	c.sum = a.sum + b.sum;
	c.a = a.a + Calc1(u << 1 | 1, mid + 1, r, a.mx);
	c.b = Calc2(u << 1, l, mid, b.mx) + b.b;
	return c;
}

void Build(int u, int l, int r) {
	if (l == r) {
		t[u] = {h[l], h[l], h[l], h[l]};
		return ;
	}
	int mid = l + r >> 1;
	Build(u << 1, l, mid);
	Build(u << 1 | 1, mid + 1, r);
	t[u] = Up(u, l, r, t[u << 1], t[u << 1 | 1]);
	return ;
} 

void Update(int u, int l, int r, int ul, int ur, int v) {
	if (ur < l || r < ul) return ;
	if (ul <= l && r <= ur) {
		Mark(u, l, r, v);
		return ;
	}
	Down(u, l, r);
	int mid = l + r >> 1;
	Update(u << 1, l, mid, ul, ur, v);
	Update(u << 1 | 1, mid + 1, r, ul, ur, v);
	t[u] = Up(u, l, r, t[u << 1], t[u << 1 | 1]);
	return ;
}

void Get(int u, int l, int r, int ql, int qr) {
	if (qr < l || r < ql) return ;
	if (ql <= l && r <= qr) {
		s.push_back({u, l, r});
		return ;
	}
	Down(u, l, r);
	int mid = l + r >> 1;
	Get(u << 1, l, mid, ql, qr);
	Get(u << 1 | 1, mid + 1, r, ql, qr);
	return ;
}

signed main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0); 
	cin >> n >> q;
	for (int i = 1; i <= n; i++) {
		cin >> h[i];
	}
	Build(1, 1, n);
	for (ll i = 1, op, l, r, x; i <= q; i++) {
		cin >> op >> l >> r;
		l++, r++;
		if (op) {
			s.clear();
			Get(1, 1, n, l, r); 
			Node x = E;
			for (auto _ : s) {
				x.sum += t[_.u].sum;
				x.a = x.a + Calc1(_.u, _.l, _.r, x.mx);
				x.mx = max(x.mx, t[_.u].mx);
			}
			reverse(s.begin(), s.end());
			x.mx = -INF;
			for (auto _ : s) {
				x.b = Calc2(_.u, _.l, _.r, x.mx) + x.b;
				x.mx = max(x.mx, t[_.u].mx);
			}
			cout << x.a + x.b - (r - l + 1) * x.mx - x.sum << '\n';
		} else {
			cin >> x;
			Update(1, 1, n, l, r, x);
		}
	}
	return 0;
}
/**
9 5
5 3 1 3 -1 1 2 5 3
1 1 6
1 0 8
1 1 6
1 3 6
1 6 6
*/
```
