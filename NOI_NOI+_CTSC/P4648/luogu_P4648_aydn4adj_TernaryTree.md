曼哈顿距离转切比雪夫距离板子题。

---

### $B=1$

排序一下直接双指针维护即可。

```cpp
int l = 1, r = 0;
while (r < n) {
	++r;
	while (l <= r && a[r][0] - a[l][0] > d) ++l;
	ans += r - l;
}
cout << ans << endl;
```

复杂度 $\Theta(n)$。

---

### $B=2$

二维曼哈顿转切比雪夫。

将 $(x,y)$ 映射到 $(p,q)=(x+y,x-y)$，则原来两点的曼哈顿距离变为切比雪夫距离（即由各维坐标差绝对值之和转换为最大值）。

按 $p$ 排序，套上 $B=1$ 时的双指针，相当于消掉了一维的限制；只需要查询 $[l,r]$ 区间内有多少个 $q$ 与当前的 $q$ 距离差不超过 $d$，可以使用权值树状数组维护。

```cpp
int l = 1, r = 0;
while (r < n) {
	++r;
	while (l <= r && a[r][0] - a[l][0] > d) tr.add(a[l++][1], -1);
	ans += tr.query(a[r][1] + d) - tr.query(a[r][1] - d - 1);
	tr.add(a[r][1], 1);
}
cout << ans << endl;
```

复杂度 $\Theta(n\log m)$。

---

### $B=3$

三维曼哈顿转切比雪夫：需要升维，$(x,y,z)$ 映射到 $(i,j,k,l)=(x+y+z,x+y-z,x-y+z,-x+y+z)$。同理此时两点距离是各维坐标差绝对值中的最大值。

继续使用双指针消掉第一维，则剩下的操作相当于三维空间内单点修改，查询一个立方体的和。使用三维树状数组维护之。

```cpp
int l = 1, r = 0;
while (r < n) {
	++r;
	while (l <= r && a[r][0] - a[l][0] > d) rt.add(a[l][1], a[l][2], a[l][3], -1), l++;
	ans += rt.query(a[r][1] - d, a[r][1] + d, a[r][2] - d, a[r][2] + d, a[r][3] - d, a[r][3] + d);
	rt.add(a[r][1], a[r][2], a[r][3], 1);
}
cout << ans << endl;
```

复杂度 $\Theta(n\log^3 m)$。

---

### $B\ge 4 \text{?}$

事实上也是可以做的。

我们考虑三维的映射，发现其曼哈顿转切比雪夫很显然可以推广。注意到映射到的每一维的系数应为 $\pm 1$ 的组合去掉正负对称的，所以我们就可以把一个 $B$ 维空间的点映射到一个 $2^{B-1}$ 维的坐标上实现曼哈顿转切比雪夫了。双指针消掉一维后继续使用高维树状数组维护，复杂度应该是 $\Theta(n\cdot 2^{B-1}+n\log ^{2^{B-1}-1}m)$。

---

## Code

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int maxn = 1e6 + 10;
const int maxm = 301;
const int of1 = 3e5;
const int of2 = 1e2;

int b, n, d, m, qwq, ans;
vector<int> a[maxn];

struct bit {
	int n, b[maxn] = {};
	void add(int p, int x) { 
//		cout << p << " " << x << endl;
		while (p <= n) b[p] += x, p += p & -p; 
	}
	int query(int p) {
		if (p < 0) return 0;
		int y = 0;
		while (p) y += b[p], p -= p & -p;
		return y;
	}
};

struct tib {
	int n;
	signed b[maxm][maxm][maxm] = {};
	void add(int x, int y, int z, int p) {
		for (int i = x; i <= n; i += i & -i) {
			for (int j = y; j <= n; j += j & -j) {
				for (int k = z; k <= n; k += k & -k) {
					b[i][j][k] += p;
				}
			}
		}
	}
	int query(int x, int y, int z) {
		x = max(x, 0ll), x = min(x, n);
		y = max(y, 0ll), y = min(y, n);
		z = max(z, 0ll), z = min(z, n);
		int p = 0;
		for (int i = x; i; i -= i & -i) {
			for (int j = y; j; j -= j & -j) {
				for (int k = z; k; k -= k & -k) {
					p += b[i][j][k];
				}
			}
		}
		return p;
	}
	int query(int il, int ir, int jl, int jr, int kl, int kr) {
		return query(ir, jr, kr) 
			- query(il - 1, jr, kr) - query(ir, jl - 1, kr) - query(ir, jr, kl - 1)
			+ query(ir, jl - 1, kl - 1) + query(il - 1, jr, kl - 1) + query(il - 1, jl - 1, kr)
			- query(il - 1, jl - 1, kl - 1);
	}
};

bit tr;
tib rt;

signed main() {
	tr.n = 1e6;
	rt.n = 300;
	cin >> b >> n >> d >> m;
	qwq = 1 << b - 1;
	for (int i = 1; i <= n; i++) {
		a[i].resize(qwq);
		for (int j = 0; j < b; j++) cin >> a[i][j];
		if (b == 2) {
			int x = a[i][0], y = a[i][1];
			a[i] = {x + y + of1, x - y + of1};
		} else if (b == 3) {
			int x = a[i][0], y = a[i][1], z = a[i][2];
			a[i] = {x + y + z + of2, x + y - z + of2, x - y + z + of2, - x + y + z + of2};
		}
	}
	sort(a + 1, a + 1 + n);
	if (b == 1) {
		int l = 1, r = 0;
		while (r < n) {
			++r;
			while (l <= r && a[r][0] - a[l][0] > d) ++l;
			ans += r - l;
		}
		cout << ans << endl;
	} else if (b == 2) {
		int l = 1, r = 0;
		while (r < n) {
			++r;
			while (l <= r && a[r][0] - a[l][0] > d) tr.add(a[l++][1], -1);
			ans += tr.query(a[r][1] + d) - tr.query(a[r][1] - d - 1);
			tr.add(a[r][1], 1);
		}
		cout << ans << endl;
	} else {
		int l = 1, r = 0;
		while (r < n) {
			++r;
			while (l <= r && a[r][0] - a[l][0] > d) rt.add(a[l][1], a[l][2], a[l][3], -1), l++;
			ans += rt.query(a[r][1] - d, a[r][1] + d, a[r][2] - d, a[r][2] + d, a[r][3] - d, a[r][3] + d);
			rt.add(a[r][1], a[r][2], a[r][3], 1);
		}
		cout << ans << endl;
	}
	return 0;
}
```
