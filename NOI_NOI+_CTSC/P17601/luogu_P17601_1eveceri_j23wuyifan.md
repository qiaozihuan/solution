考虑 DP，只和最后两个点有关，设计 $f[t][i][j]$ 为选了 $t$ 个点，最后两个是 $i,j$，转移就暴力枚举 $k$，判断能否转移，以 $A$ 为开头和以 $A$ 结尾的方案数是一样的，所以 $ans_A = \sum_{i=1}^{n}f[5][i][A]$。时间复杂度为 $O(kn^3)$，$k=5$，过不了。考虑如何优化，以 $j$ 为原点，把所有点按照极角排序，对于每个 $i,j$ 能转移到的一定是一段区间，直接双指针，前缀和优化一下容易做到 $O(kn^2 \log n)$。

但是五元组可能会重复的元素，重复的一定是 $A$ 和 $E$，因为若 $A$ 和 $D$ 重合，则三角形有两个钝角，这是不可能的。考虑统计 $A=E$ 的方案数，肯定是要枚举 $A$ 的，再枚举一下 $C$，由于 $\angle ABC,\angle CDA$ 均 $>\frac{\pi}2$。容易求出 $B,D$ 的所有可能取值，接下来只要满足 $\angle BCD > \frac{\pi}{2}$ 即可。还是以 $C$ 以原点，把所有点按照极角排序，双指针统计答案即可。时间复杂度为 $O(n^3)$。总时间复杂度为 $O(n^3+kn^2 \log n)$，需要注意常数。

```cpp
inline int cross(const node &a, const node &b) {
	return a.x * b.y - a.y * b.x;
}
inline int dot(const node &a, const node &b) {
	return a.x * b.x + a.y * b.y;
}
inline bool chk(const node &a) {
	return a.y < 0 || (a.y == 0 && a.x < 0);
}
inline bool cmp(const node &a, const node &b) {
	if (chk(a) != chk(b)) return chk(a) < chk(b);
	return cross(a, b) > 0;
}
signed main() {
	cin >> n;
	for (int i = 1; i <= n; i ++) cin >> x[i] >> y[i];
	for (int c = 1; c <= n; c ++) {
		int m = 0;
		for (int i = 1; i <= n; i ++) {
			if (i == c) continue;
			int dx = x[i] - x[c], dy = y[i] - y[c];
			a[c][++ m] = {dx, dy, dx * dx + dy * dy, i};
			f[2][c][i] = 1;
		}
		sort(a[c] + 1, a[c] + m + 1, cmp);
	}
	for (int len = 3; len <= 5; len ++)
		for (int j = 1; j <= n; j ++) {
			int m = n - 1;
			for (int i = 1; i <= m; i ++)
				b[i] = b[i + m] = a[j][i];
			for (int i = 1; i <= m * 2; i ++)
				pre[i] = pre[i - 1] + f[len - 1][b[i].id][j];
			int l = 2, r = 2;
			for (int i = 1; i <= m; i ++) {
				l = max(l, i + 1);
				while (l < i + m && cross(b[i], b[l]) >= 0
				    && dot(b[i], b[l]) >= 0) l ++;
				r = max(r, l);
				while (r < i + m && dot(b[i], b[r]) < 0) r ++;
				f[len][j][b[i].id] = pre[r - 1] - pre[l - 1];
			}
		}
	for (int i = 1; i <= n; i ++)
		for (int j = 1; j <= n; j ++)
			ans[i] += f[5][j][i];
	for (int c = 1; c <= n; c ++) {
		for (int t = 1; t <= n; t ++) {
			if (t == c) continue;
			int m = 0, dx = x[t] - x[c], dy = y[t] - y[c];
			for (int i = 1; i < n; i ++) {
				const node &p = a[c][i];
				if (dx * p.x + dy * p.y > p.d) b[++ m] = p;
			}
			if (m < 2) continue;
			for (int i = 1; i <= m; i ++) b[i + m] = b[i];
			int s = 1;
			for (int i = 1; i <= m; i ++) {
				if (cross(b[i], b[i + 1]) < 0) {
					s = i + 1;
					break;
				}
			}
			int cnt = 0, r = s + 1;
			for (int i = s; i < s + m; i ++) {
				r = max(r, i + 1);
				while (r < s + m && dot(b[i], b[r]) >= 0) r ++;
				cnt += s + m - r;
			}
			ans[t] -= cnt * 2;
		}
	}
	for (int i = 1; i <= n; i ++) cout << ans[i] << '\n';
	return 0;
}
```
