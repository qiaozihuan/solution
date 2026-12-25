### [P8321 『JROI-4』沈阳大街 2](https://www.luogu.com.cn/problem/P8321)
### Solution
将排列转化为两序列匹配问题，于是将 $A_i$，$B_i$ 都放进一个数组 $C$，然后降序排序，这样 $\min(A_i,B_{\pi(i)})$ 就是 $C$ 中靠后的一个，方便 DP。给 $A$，$B$ 各一个颜色，定义 $f_{i,j}$ 表示 $C$ 中的第 $i$ 个，匹配了 $j$ 组的价值和。则有 $f_{i,j}=f_{i-1,j}+f_{i-1,j-1}\times (k-j+1)\times C_{i}$，其中 $k$ 是 $C_{1\sim i}$ 中与 $C_i$ 颜色不同的个数。时空复杂度 $\mathcal O(n^2)$。
### Code
```cpp
void mian() {
	scanf("%d", &n);
	auto add = [&](int &x, int y) { x += y, x >= mod && (x -= mod); };
	for (int i = 1; i <= n; i ++ ) scanf("%d", &w[i].x), w[i].y = 1;
	for (int i = 1; i <= n; i ++ ) scanf("%d", &w[i + n].x), w[i + n].y = 2;
	sort(w + 1, w + 1 + 2 * n); f[0][0] = 1;
	int c1 = 0, c2 = 0;
	for (int i = 1; i <= n * 2; i ++ ) {
		w[i].y == 1 ? c1 ++ : c2 ++ ;
		for (int j = 0; j <= n; j ++ ) {
			int c = w[i].y == 1 ? c2 : c1;
			f[i][j] = f[i - 1][j];
			if (j && c > j - 1) add(f[i][j], (LL)f[i - 1][j - 1] * (c - (j - 1)) % mod * w[i].x % mod);
		}
	}
	int res = f[n * 2][n];
	for (int i = 1; i <= n; i ++ ) res = (LL)res * inv(i) % mod;
	printf("%d\n", res);
}
```
