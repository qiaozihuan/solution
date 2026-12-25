做了 2h，太菜了。调试了依托。

这题数据水 $n\sqrt{HW}$ 也能跑。我呃呃。

---

看到这类问题首先联想到差分。那么考虑怎么作题目中的修改操作。可以将原题中的修改操作这样拆成若干个矩阵加：

![](https://cdn.luogu.com.cn/upload/image_hosting/hpxnofv6.png)

~~画的有点丑见谅。~~

最外面的加和里面的肯定不相关，所以我们直接做掉最外面的加法操作，考虑内部在差分数组上的修改（用红色标出）：

![](https://cdn.luogu.com.cn/upload/image_hosting/xpoqeucm.png)

所以其本质上是在差分数组上选了两条斜线加 / 减修改。这一点我们拆开来对差分数组再使用差分数组即可。

但是还没做完，因为可能这样的矩阵会超出原矩阵的范围。所以要作一些平移操作。

具体细节看代码吧。

---

鲜花：随手一发最优解。

```cpp
const int N = 5e6 + 10;
int n, m, k, q;
ll dd[N], dd_[N], ddr[N], ddc[N], s[N];

inline int id(int x, int y) {
	return x * (m + 1) + y;
}

inline void modify1(int lx, int ly, int rx, int ry, int dif) {
	int tmp = 0;
	if (lx < 1 || ly < 1) {
		tmp = max(1 - lx, 1 - ly);
		if (lx <= ly) {
			int l = max(ly, 1ll);
			ddr[id(1, l)] += dif, ddr[id(1, ly + tmp)] -= dif;
			s[id(1, 1)] += 1ll * dif * (l - ly);
		} else {
			int l = max(lx, 1ll);
			ddc[id(l, 1)] += dif, ddc[id(lx + tmp, 1)] -= dif;
			s[id(1, 1)] += 1ll * dif * (l - lx);
		}
	}
	if (lx + tmp <= n && ly + tmp <= m) dd[id(lx + tmp, ly + tmp)] += dif;
	if (rx < n && ry < m) dd[id(rx + 1, ry + 1)] -= dif;
}
inline void modify2(int lx, int ly, int rx, int ry, int dif) {
	if (lx < 1) {
		int tmp = 1 - lx, l = lx + ly;
		if (l <= m) ddr[id(1, l)] += dif;
		if (ly + 1 <= m) ddr[id(1, ly + 1)] -= dif;
		lx += tmp, ly -= tmp;
	}
	int tmp = max(0ll, ly - m);
	lx += tmp, ly -= tmp;
	if (ry < 1) {
		int tmp = 1 - ry, l = rx + ry;
		if (l <= n) ddc[id(l, 1)] += dif;
		if (rx + 1 <= n) ddc[id(rx + 1, 1)] -= dif;
		rx -= tmp, ry += tmp;
	}
	tmp = max(0ll, rx - n);
	rx -= tmp, ry += tmp;
	dd_[id(lx, ly)] += dif;
	if (rx < n && ry > 1) dd_[id(rx + 1, ry - 1)] -= dif;
}
inline void modify(int x, int y, int dif) {
	if (x <= n && y <= m) s[id(max(x, 1ll), max(y, 1ll))] += dif;
}
signed main() {
	rin >> n >> m >> k;
	for (int i = 1, x, y, a, b; i <= k; ++i) {
		rin >> x >> y >> a >> b;
		int len = a / b, rem = a % b;
		if (len) {
			modify1(x - len + 1, y - len + 1, x + len, y + len, b);
			if (x != n || y != m) modify2(x - len + 1, y + len, x + len, y - len + 1, -b);
		}
		modify(x - len, y - len, rem);
		modify(x - len, y + len + 1, -rem);
		modify(x + len + 1, y - len, -rem);
		modify(x + len + 1, y + len + 1, rem);
	}
	for (int i = 1; i <= n; ++i)
		for (int j = 1; j <= m; ++j) {
			dd[id(i, j)] += dd[id(i - 1, j - 1)];
			ddr[id(i, j)] += ddr[id(i, j - 1)];
			ddc[id(i, j)] += ddc[id(i - 1, j)];
		}
	for (int i = 2; i <= n; ++i)
		for (int j = 1; j < m; ++j)
			dd_[id(i, j)] += dd_[id(i - 1, j + 1)];
	for (int i = 1; i <= n; ++i)
		for (int j = 1; j <= m; ++j)
			s[id(i, j)] += dd[id(i, j)] + ddr[id(i, j)] + ddc[id(i, j)] + dd_[id(i, j)];
	for (int i = 1; i <= n; ++i)
		for (int j = 1; j <= m; ++j)
			s[id(i, j)] += s[id(i - 1, j)] + s[id(i, j - 1)] - s[id(i - 1, j - 1)];
	for (int i = 1; i <= n; ++i)
		for (int j = 1; j <= m; ++j)
			s[id(i, j)] += s[id(i - 1, j)] + s[id(i, j - 1)] - s[id(i - 1, j - 1)];
	rin >> q;
	for (int i = 1, x1, y1, x2, y2; i <= q; ++i) {
		rin >> x1 >> y1 >> x2 >> y2;
		ll ans = (s[id(x2, y2)] - s[id(x1 - 1, y2)] - s[id(x2, y1 - 1)] + s[id(x1 - 1, y1 - 1)]), sz = (x2 - x1 + 1) * (y2 - y1 + 1);
		if (((ans % sz) << 1) >= sz) cout << ans / sz + 1 << endl;
		else cout << ans / sz << endl;
	}
	return 0;
}
```
